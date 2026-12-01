<script lang="ts">
	let {
		x = 220,
		y = 220,
		rpm = 950,
		coolantTemp = 30, // Triggers 5th cold-start injector below 45°C
		coldStart = undefined // Optional manual override (boolean)
	}: {
		x?: number;
		y?: number;
		rpm: number;
		coolantTemp?: number;
		coldStart?: boolean;
	} = $props();

	const radius = 200;

	// 3S-GTE firing order: 1 - 3 - 4 - 2 (720° full 4-stroke cycle)
	// Crankshaft throws: Cyl 1 & 4 at 0°, Cyl 2 & 3 at 180°
	// Phase offsets so TDC firing occurs in sequence: Cyl 1 (0°), Cyl 3 (180°), Cyl 4 (360°), Cyl 2 (540°)
	const cylinders = [
		{ id: 1, phaseOffset: 0 },
		{ id: 2, phaseOffset: 180 },
		{ id: 3, phaseOffset: 540 },
		{ id: 4, phaseOffset: 360 }
	];

	// Structural coordinates inside r=200 circular instrument bezel
	const plenumX = $derived(x - 162);
	const plenumY = $derived(y - 98);
	const plenumW = 42;
	const plenumH = 84;
	const tvisPlateX = $derived(plenumX + plenumW + 10);

	const blockLeft = $derived(x - 78);
	const blockWidth = 172;
	const cylSpacing = 41;
	const firstCylX = $derived(x - 58);

	const valveCoverTopY = $derived(y - 96);
	const camY = $derived(y - 78);
	const headTopY = $derived(y - 58);
	const deckY = $derived(y - 30); // Head-to-block deck / pent-roof combustion dome
	const boreHeight = 74;
	const crankCenterY = $derived(y + 82);

	const pistonWidth = 28;
	const pistonHeight = 19;
	const crankThrow = 14.5; // 29px total stroke
	const conRodLength = 52;

	// Continuous 0..720° crankshaft angle
	let crankAngle = $state(0);

	// 5th Cold-Start Injector active when coolant < 45°C or manually overridden
	let isColdStartActive = $derived(coldStart !== undefined ? coldStart : coolantTemp < 45);

	// Gen 2 3S-GTE T-VIS opens secondary runners at ~4,200 RPM
	let isTvisOpen = $derived(rpm >= 4200);

	/**
	 * Converts real engine RPM into a visually readable 4-stroke cycle rate.
	 * Ramps up naturally from idle, then levels out asymptotically (~1.75 cycles/sec)
	 * so dual-runner flow, valve lifts, injector pulses, and sparks remain legible.
	 */
	function rpmToVisualCyclesPerSec(currentRpm: number): number {
		if (currentRpm <= 0) return 0;
		const maxVisualCycles = 1.75;
		const kneeRpm = 2600;
		return maxVisualCycles * (1 - Math.exp(-currentRpm / kneeRpm));
	}

	$effect(() => {
		let frameId: number;
		let lastTime = performance.now();

		const tick = (now: number) => {
			const dt = Math.min(0.05, (now - lastTime) / 1000);
			lastTime = now;

			const cyclesPerSec = rpmToVisualCyclesPerSec(rpm);
			if (cyclesPerSec > 0) {
				crankAngle = (crankAngle + cyclesPerSec * 720 * dt) % 720;
			}

			frameId = requestAnimationFrame(tick);
		};

		frameId = requestAnimationFrame(tick);
		return () => cancelAnimationFrame(frameId);
	});

	/**
	 * Full 4-stroke kinematic & valvetrain state for a single cylinder:
	 *   0°   .. 180° : Intake Stroke (Intake valves open, port injector sprays)
	 *   180° .. 360° : Compression Stroke (All valves closed, mixture compressed)
	 *   360° .. 540° : Power Stroke (Spark at ~352°..386°, combustion pressure drives piston)
	 *   540° .. 720° : Exhaust Stroke (Exhaust valves open, spent gas exits to twin-scroll CT26)
	 */
	function getCylinderState(phaseOffset: number) {
		const localAngle = (crankAngle + phaseOffset) % 720;
		const crankRad = ((localAngle % 360) * Math.PI) / 180;

		// Crankpin cartesian offset (0° = straight up at TDC)
		const pinDx = Math.sin(crankRad) * crankThrow;
		const pinDy = -Math.cos(crankRad) * crankThrow;

		// Exact slider-crank wrist pin Y position
		const wristY =
			crankCenterY + pinDy - Math.sqrt(Math.max(0, conRodLength * conRodLength - pinDx * pinDx));
		const pistonTopY = wristY - 6.5;

		// DOHC camshafts rotate at exact 1/2 crankshaft speed
		const camAngle = localAngle / 2;

		// Smooth sinusoidal valve lift curves (0..1)
		let intakeLift = 0;
		if (localAngle >= 710) {
			intakeLift = Math.sin(((localAngle - 710) / 215) * Math.PI);
		} else if (localAngle <= 205) {
			intakeLift = Math.sin(((localAngle + 10) / 215) * Math.PI);
		}

		let exhaustLift = 0;
		if (localAngle >= 515) {
			exhaustLift = Math.sin(((localAngle - 515) / 215) * Math.PI);
		} else if (localAngle <= 10) {
			exhaustLift = Math.sin(((localAngle + 205) / 215) * Math.PI);
		}

		// Port fuel injector sprays into intake port ahead of & during intake valve lift
		const isInjecting = rpm > 0 && localAngle >= 10 && localAngle <= 165;

		// Ignition spark fires at end of compression stroke (BTDC 352° to ATDC 386°)
		const isSparking = rpm > 0 && localAngle >= 352 && localAngle <= 386;

		// Combustion flame front expansion during power stroke (360°..510°)
		const combustionIntensity =
			rpm > 0 && localAngle >= 360 && localAngle <= 510
				? Math.sin(((localAngle - 360) / 150) * Math.PI)
				: 0;

		// Fresh air/fuel charge intensity during intake & compression
		let chargeIntensity = 0;
		if (rpm > 0) {
			if (localAngle <= 180) {
				chargeIntensity = (localAngle / 180) * 0.28;
			} else if (localAngle <= 360) {
				chargeIntensity = 0.28 + ((localAngle - 180) / 180) * 0.32;
			}
		}

		// Exhaust gas pulse intensity during exhaust stroke
		const exhaustIntensity =
			rpm > 0 && localAngle >= 530 && localAngle <= 715
				? Math.sin(((localAngle - 530) / 185) * Math.PI)
				: 0;

		return {
			localAngle,
			camAngle,
			pinDx,
			pinDy,
			wristY,
			pistonTopY,
			intakeLift,
			exhaustLift,
			isInjecting,
			isSparking,
			combustionIntensity,
			chargeIntensity,
			exhaustIntensity
		};
	}

	// 5th Cold-Start Injector pulses into plenum during cold cranking/warmup
	let isColdInjectorPulsing = $derived.by(() => {
		if (!isColdStartActive || rpm <= 0) return false;
		const mod360 = crankAngle % 360;
		return mod360 >= 15 && mod360 <= 125;
	});

	// Overall exhaust manifold pulse activity (drives CT26 turbine glow)
	let manifoldExhaustActivity = $derived.by(() => {
		if (rpm <= 0) return 0;
		return Math.max(
			...cylinders.map((c) => {
				const a = (crankAngle + c.phaseOffset) % 720;
				return a >= 530 && a <= 715 ? Math.sin(((a - 530) / 185) * Math.PI) : 0;
			})
		);
	});
</script>

<defs>
	<!-- Outer Bezel matching ST185 Hooded Cluster Trim -->
	<linearGradient id="eng-bezel" x1="0%" y1="0%" x2="0%" y2="100%">
		<stop offset="0%" stop-color="#3f3f46" />
		<stop offset="30%" stop-color="#18181b" />
		<stop offset="85%" stop-color="#09090b" />
		<stop offset="100%" stop-color="#27272a" />
	</linearGradient>

	<!-- Signature 90s Toyota Charcoal & Lime-Green Backlight Glow -->
	<radialGradient id="eng-dial-bg" cx="50%" cy="35%" r="62%">
		<stop offset="0%" stop-color="#365314" stop-opacity="0.32" />
		<stop offset="55%" stop-color="#14171a" stop-opacity="0.95" />
		<stop offset="100%" stop-color="#0a0b0d" stop-opacity="1" />
	</radialGradient>

	<!-- Cast Aluminum Head & Plenum Metallic Shading -->
	<linearGradient id="cast-aluminum" x1="0%" y1="0%" x2="100%" y2="100%">
		<stop offset="0%" stop-color="#27272a" />
		<stop offset="50%" stop-color="#18181b" />
		<stop offset="100%" stop-color="#121316" />
	</linearGradient>

	<!-- Forged 3S-GTE Piston Skirt Gradient -->
	<linearGradient id="piston-metal" x1="0%" y1="0%" x2="100%" y2="0%">
		<stop offset="0%" stop-color="#52525b" />
		<stop offset="32%" stop-color="#d4d4d8" />
		<stop offset="68%" stop-color="#71717a" />
		<stop offset="100%" stop-color="#3f3f46" />
	</linearGradient>

	<!-- Port Fuel Injector Atomized Mist -->
	<linearGradient id="port-fuel-spray" x1="0%" y1="0%" x2="100%" y2="100%">
		<stop offset="0%" stop-color="#38bdf8" stop-opacity="0.95" />
		<stop offset="100%" stop-color="#0284c7" stop-opacity="0.05" />
	</linearGradient>

	<!-- 5th Cold-Start Injector Plenum Spray -->
	<linearGradient id="csi-plenum-spray" x1="0%" y1="0%" x2="0%" y2="100%">
		<stop offset="0%" stop-color="#38bdf8" stop-opacity="0.95" />
		<stop offset="100%" stop-color="#38bdf8" stop-opacity="0.0" />
	</linearGradient>

	<!-- Power Stroke Combustion Flame Gradient -->
	<linearGradient id="combustion-flame" x1="0%" y1="0%" x2="0%" y2="100%">
		<stop offset="0%" stop-color="#ff4500" stop-opacity="0.95" />
		<stop offset="55%" stop-color="#f97316" stop-opacity="0.5" />
		<stop offset="100%" stop-color="#f97316" stop-opacity="0" />
	</linearGradient>

	<!-- Electric Spark Bloom Filter -->
	<filter id="spark-bloom" x="-80%" y="-80%" width="260%" height="260%">
		<feGaussianBlur stdDeviation="2.4" result="blur" />
		<feMerge>
			<feMergeNode in="blur" />
			<feMergeNode in="SourceGraphic" />
		</feMerge>
	</filter>
</defs>

<g class="st185-engine-viz">
	<!-- Outer Bezel & Dial Background -->
	<circle cx={x} cy={y} r={radius} fill="#0c0d0f" stroke="url(#eng-bezel)" stroke-width="9" />
	<circle cx={x} cy={y} r={radius - 5} fill="url(#eng-dial-bg)" />
	<circle
		cx={x}
		cy={y}
		r={radius - 6}
		fill="none"
		stroke="#3f3f46"
		stroke-width="1"
		opacity="0.55"
	/>

	<!-- Header: Engine Code & Firing Order -->
	<text x={x} y={y - 154} text-anchor="middle" class="title-text">3S-GTE GEN2 • 1-3-4-2</text>

	<!-- ==================== LEFT: GEN 2 PLENUM, 5TH CSI & T-VIS DUAL RUNNERS ==================== -->
	<!-- Throttle Body Inlet Neck (Top of Plenum) -->
	<rect
		x={plenumX + 11}
		y={plenumY - 17}
		width="20"
		height="19"
		rx="2"
		fill="#18181b"
		stroke="#52525b"
		stroke-width="1.3"
	/>
	<!-- Throttle Butterfly Valve -->
	<line
		x1={plenumX + 13}
		y1={plenumY - 8}
		x2={plenumX + 29}
		y2={plenumY - 8}
		stroke="#a3e635"
		stroke-width="1.6"
		transform="rotate({Math.min(82, (rpm / 6500) * 82)} {plenumX + 21} {plenumY - 8})"
	/>

	<!-- Gen 2 Cast Aluminum Intake Plenum Chamber -->
	<rect
		x={plenumX}
		y={plenumY}
		width={plenumW}
		height={plenumH}
		rx="9"
		fill="url(#cast-aluminum)"
		stroke="#52525b"
		stroke-width="1.5"
	/>
	<!-- External Plenum Strengthening Ribs (Characteristic Gen 2 Casting) -->
	<line
		x1={plenumX + 4}
		y1={plenumY + 26}
		x2={plenumX + plenumW - 4}
		y2={plenumY + 26}
		stroke="#3f3f46"
		stroke-width="1"
	/>
	<line
		x1={plenumX + 4}
		y1={plenumY + 56}
		x2={plenumX + plenumW - 4}
		y2={plenumY + 56}
		stroke="#3f3f46"
		stroke-width="1"
	/>

	<!-- Plenum Cold-Start Mist Fill -->
	{#if isColdInjectorPulsing}
		<rect
			x={plenumX + 2}
			y={plenumY + 2}
			width={plenumW - 4}
			height={plenumH - 4}
			rx="7"
			fill="#38bdf8"
			opacity="0.16"
		/>
	{/if}

	<!-- 5th Cold-Start Injector (Bolted into Top-Left Plenum Boss) -->
	<g transform="translate({plenumX + 8}, {plenumY + 2})">
		<rect
			x="-3.8"
			y="-7"
			width="7.6"
			height="10"
			rx="1.5"
			fill={isColdStartActive ? '#0284c7' : '#27272a'}
			stroke={isColdStartActive ? '#7dd3fc' : '#52525b'}
			stroke-width="1"
		/>
		<polygon points="-1.8,3 1.8,3 1.1,7 -1.1,7" fill="#94a3b8" />
		{#if isColdInjectorPulsing}
			<polygon points="-1,7 -10,50 16,50 1,7" fill="url(#csi-plenum-spray)" />
		{/if}
	</g>
	<text
		x={plenumX + 11}
		y={plenumY + plenumH / 2 + 4}
		text-anchor="middle"
		transform="rotate(-90 {plenumX + 11} {plenumY + plenumH / 2 + 4})"
		class="plenum-label"
	>
		PLENUM
	</text>

	<!-- T-VIS Vacuum Actuator Pod (Mounted below Plenum) -->
	<g transform="translate({tvisPlateX + 6}, {plenumY + plenumH + 14})">
		<!-- Vacuum Diaphragm Canister -->
		<rect
			x="-9"
			y="-4"
			width="18"
			height="10"
			rx="3"
			fill="#18181b"
			stroke={isTvisOpen ? '#a3e635' : '#52525b'}
			stroke-width="1.1"
		/>
		<!-- Actuator Linkage Rod up to T-VIS Butterfly Shaft -->
		<line
			x1="0"
			y1={isTvisOpen ? -4 : -8}
			x2="0"
			y2={-18}
			stroke={isTvisOpen ? '#a3e635' : '#71717a'}
			stroke-width="1.4"
		/>
		<text x="0" y="14" text-anchor="middle" class="tvis-subtag">T-VIS</text>
	</g>

	<!-- T-VIS Sandwich Plate Housing (8-Port Split: 4 Primary + 4 Secondary Runners) -->
	<rect
		x={tvisPlateX}
		y={plenumY + 4}
		width="12"
		height={plenumH - 8}
		rx="2"
		fill="#1c1e22"
		stroke={isTvisOpen ? '#84cc16' : '#52525b'}
		stroke-width="1.2"
	/>

	<!-- Dual Runners per Cylinder: Primary (Always Open) + Secondary (T-VIS Butterfly Controlled) -->
	{#each cylinders as cyl, idx}
		{@const cx = firstCylX + idx * cylSpacing}
		{@const st = getCylinderState(cyl.phaseOffset)}
		{@const baseRunnerY = plenumY + 11 + idx * 18}
		{@const isIntakeFlowing = rpm > 0 && st.intakeLift > 0.12}

		<!-- Primary Runner (Upper — Always Open for High Low-RPM Velocity) -->
		<path
			d="M {plenumX + plenumW} {baseRunnerY}
			   L {tvisPlateX + 12} {baseRunnerY}
			   C {tvisPlateX + 24} {baseRunnerY}, {cx - 22} {headTopY + 12}, {cx - 9} {deckY - 4}"
			fill="none"
			stroke={isIntakeFlowing ? '#38bdf8' : '#3f3f46'}
			stroke-width="2.6"
			stroke-linecap="round"
			opacity={isIntakeFlowing ? 0.9 : 0.75}
		/>

		<!-- Secondary Runner (Lower — Gated by T-VIS Butterfly Plate) -->
		<path
			d="M {plenumX + plenumW} {baseRunnerY + 6}
			   L {tvisPlateX + 12} {baseRunnerY + 6}
			   C {tvisPlateX + 24} {baseRunnerY + 6}, {cx - 20} {headTopY + 18}, {cx - 7} {deckY - 4}"
			fill="none"
			stroke={isIntakeFlowing && isTvisOpen ? '#38bdf8' : '#27272a'}
			stroke-width="2.6"
			stroke-linecap="round"
			opacity={isIntakeFlowing && isTvisOpen ? 0.9 : 0.65}
		/>

		<!-- Animated T-VIS Butterfly Valve Blade inside Secondary Port -->
		<line
			x1={tvisPlateX + 3}
			y1={baseRunnerY + 6}
			x2={tvisPlateX + 9}
			y2={baseRunnerY + 6}
			stroke={isTvisOpen ? '#a3e635' : '#f97316'}
			stroke-width="1.6"
			stroke-linecap="round"
			transform="rotate({isTvisOpen ? 0 : 82} {tvisPlateX + 6} {baseRunnerY + 6})"
		/>
	{/each}

	<!-- ==================== RIGHT: TWIN-SCROLL EXHAUST MANIFOLD & CT26 TURBO ==================== -->
	<!-- Paired Twin-Scroll Runners (1+4 Outer Scroll, 2+3 Inner Scroll) -->
	{#each cylinders as cyl, idx}
		{@const cx = firstCylX + idx * cylSpacing}
		{@const st = getCylinderState(cyl.phaseOffset)}
		{@const isOuterScroll = cyl.id === 1 || cyl.id === 4}
		{@const targetY = isOuterScroll ? y - 28 : y - 14}
		<path
			d="M {cx + 9} {deckY - 4}
			   C {cx + 20} {headTopY + 12}, {blockLeft + blockWidth + 12} {y - 46 + idx * 9}, {blockLeft +
				blockWidth +
				22} {targetY}"
			fill="none"
			stroke={st.exhaustIntensity > 0.1 ? '#f97316' : '#3f3f46'}
			stroke-width="4"
			stroke-linecap="round"
			opacity={st.exhaustIntensity > 0.1 ? 0.35 + st.exhaustIntensity * 0.65 : 0.7}
		/>
	{/each}

	<!-- CT26 Twin-Scroll Turbocharger Assembly -->
	<g transform="translate({blockLeft + blockWidth + 30}, {y - 20})">
		<!-- Twin-Scroll Divided Turbine Housing -->
		<circle
			cx="0"
			cy="0"
			r="17"
			fill="#18181b"
			stroke={manifoldExhaustActivity > 0.2 ? '#fb923c' : '#52525b'}
			stroke-width="2"
		/>
		<circle cx="0" cy="0" r="12.5" fill="none" stroke="#3f3f46" stroke-width="0.9" stroke-dasharray="4 2" />
		<!-- Spinning CT26 Turbine Impeller -->
		<g transform="rotate({(crankAngle * 2.5) % 360})">
			<circle cx="0" cy="0" r="8.5" fill="#090a0d" stroke="#71717a" stroke-width="1" />
			<line x1="-7.5" y1="0" x2="7.5" y2="0" stroke="#a1a1aa" stroke-width="1.2" />
			<line x1="0" y1="-7.5" x2="0" y2="7.5" stroke="#a1a1aa" stroke-width="1.2" />
			<line x1="-5.3" y1="-5.3" x2="5.3" y2="5.3" stroke="#71717a" stroke-width="1" />
			<line x1="-5.3" y1="5.3" x2="5.3" y2="-5.3" stroke="#71717a" stroke-width="1" />
		</g>
		<text x="0" y="27" text-anchor="middle" class="turbo-tag">CT26</text>
		<text x="0" y="35" text-anchor="middle" class="turbo-subtag">TWIN-SCROLL</text>
	</g>

	<!-- ==================== CENTER: YAMAHA-CAST 3S-GTE HEAD, BLOCK & CRANKCASE ==================== -->
	<!-- Two-Piece DOHC Valve Cover with Raised Cam Galleries & Center Spark Valley -->
	<path
		d="M {blockLeft - 3} {headTopY}
		   L {blockLeft - 3} {valveCoverTopY + 5}
		   Q {blockLeft - 3} {valveCoverTopY}, {blockLeft + 4} {valveCoverTopY}
		   L {x - 16} {valveCoverTopY}
		   L {x - 10} {valveCoverTopY + 7}
		   L {x + 16} {valveCoverTopY + 7}
		   L {x + 22} {valveCoverTopY}
		   L {blockLeft + blockWidth - 4} {valveCoverTopY}
		   Q {blockLeft + blockWidth + 3} {valveCoverTopY}, {blockLeft + blockWidth + 3} {valveCoverTopY + 5}
		   L {blockLeft + blockWidth + 3} {headTopY} Z"
		fill="url(#cast-aluminum)"
		stroke="#52525b"
		stroke-width="1.3"
	/>
	<!-- Oil Filler Cap on Intake Cam Cover (Left Top) -->
	<rect
		x={blockLeft + 10}
		y={valveCoverTopY - 4}
		width="14"
		height="4"
		rx="1"
		fill="#27272a"
		stroke="#71717a"
		stroke-width="0.9"
	/>
	<!-- Timing Belt Upper Cover Reference (Front of Head) -->
	<rect
		x={blockLeft - 6}
		y={valveCoverTopY + 4}
		width="4"
		height={deckY - valveCoverTopY - 4}
		rx="1"
		fill="#18181b"
		stroke="#3f3f46"
		stroke-width="0.9"
	/>

	<!-- Aluminum Cylinder Head Casting -->
	<rect
		x={blockLeft}
		y={headTopY}
		width={blockWidth}
		height={deckY - headTopY}
		fill="#14161b"
		stroke="#3f3f46"
		stroke-width="1.3"
	/>
	<!-- Head Gasket Seam Line -->
	<line
		x1={blockLeft - 1}
		y1={deckY}
		x2={blockLeft + blockWidth + 1}
		y2={deckY}
		stroke="#71717a"
		stroke-width="1.4"
	/>

	<!-- Ribbed Cast-Iron 3S Cylinder Block -->
	<rect
		x={blockLeft}
		y={deckY}
		width={blockWidth}
		height={boreHeight}
		fill="#111317"
		stroke="#3f3f46"
		stroke-width="1.5"
	/>
	<!-- External Cast-Iron Block Strengthening Ribs -->
	<line x1={blockLeft + 2} y1={deckY + 24} x2={blockLeft + blockWidth - 2} y2={deckY + 24} stroke="#27272a" stroke-width="1.2" />
	<line x1={blockLeft + 2} y1={deckY + 50} x2={blockLeft + blockWidth - 2} y2={deckY + 50} stroke="#27272a" stroke-width="1.2" />

	<!-- Stepped Lower Crankcase & Oil Sump -->
	<path
		d="M {blockLeft + 4} {deckY + boreHeight}
		   L {blockLeft + blockWidth - 4} {deckY + boreHeight}
		   L {blockLeft + blockWidth - 10} {crankCenterY + 14}
		   L {blockLeft + blockWidth - 22} {crankCenterY + 25}
		   L {blockLeft + 22} {crankCenterY + 25}
		   L {blockLeft + 10} {crankCenterY + 14} Z"
		fill="#0d0f12"
		stroke="#3f3f46"
		stroke-width="1.3"
	/>

	<!-- Crankshaft Centerline -->
	<line
		x1={blockLeft + 12}
		y1={crankCenterY}
		x2={blockLeft + blockWidth - 12}
		y2={crankCenterY}
		stroke="#27272a"
		stroke-width="2"
		stroke-dasharray="4 3"
	/>

	<!-- ==================== 4 CYLINDERS: WATER JACKETS, CAMS, VALVES, INJECTORS & PISTONS ==================== -->
	{#each cylinders as cyl, idx}
		{@const cx = firstCylX + idx * cylSpacing}
		{@const st = getCylinderState(cyl.phaseOffset)}
		{@const inValveDrop = st.intakeLift * 5.2}
		{@const exValveDrop = st.exhaustLift * 5.2}

		<!-- Coolant Water Jackets flanking each Cylinder Bore -->
		<rect
			x={cx - 19}
			y={deckY + 4}
			width="2.5"
			height={boreHeight - 14}
			rx="1"
			fill="#0c4a6e"
			opacity="0.65"
		/>
		<rect
			x={cx + 16.5}
			y={deckY + 4}
			width="2.5"
			height={boreHeight - 14}
			rx="1"
			fill="#0c4a6e"
			opacity="0.65"
		/>

		<!-- Port Fuel Injector (Angled into Intake Port on Left of Head) -->
		<g transform="translate({cx - 16}, {headTopY + 5}) rotate(-48)">
			<rect
				x="-2.3"
				y="-6.5"
				width="4.6"
				height="8.5"
				rx="1"
				fill={st.isInjecting ? '#0284c7' : '#27272a'}
				stroke={st.isInjecting ? '#7dd3fc' : '#52525b'}
				stroke-width="0.9"
			/>
			{#if st.isInjecting}
				<polygon points="-1,2 -4.2,13 4.2,13 1,2" fill="url(#port-fuel-spray)" />
			{/if}
		</g>

		<!-- DOHC Cam Lobes (Intake Left, Exhaust Right — rotate at 1/2 crank speed) -->
		<g transform="translate({cx - 7.5}, {camY}) rotate({st.camAngle})">
			<path
				d="M -3.5 0 A 3.5 3.5 0 1 1 3.5 0 L 1.5 6.4 A 1.5 1.5 0 0 1 -1.5 6.4 Z"
				fill="#71717a"
				stroke="#d4d4d8"
				stroke-width="0.7"
			/>
			<circle cx="0" cy="0" r="1.4" fill="#18181b" />
		</g>
		<g transform="translate({cx + 7.5}, {camY}) rotate({st.camAngle - 115})">
			<path
				d="M -3.5 0 A 3.5 3.5 0 1 1 3.5 0 L 1.5 6.4 A 1.5 1.5 0 0 1 -1.5 6.4 Z"
				fill="#71717a"
				stroke="#d4d4d8"
				stroke-width="0.7"
			/>
			<circle cx="0" cy="0" r="1.4" fill="#18181b" />
		</g>

		<!-- Cylinder Bore Sleeve -->
		<rect
			x={cx - 15.5}
			y={deckY}
			width="31"
			height={boreHeight}
			fill="#090a0d"
			stroke="#27272a"
			stroke-width="1"
		/>

		<!-- 4-Valve Pent-Roof Combustion Chamber Dome -->
		<polygon
			points="{cx - 15},{deckY} {cx - 5.5},{deckY - 6} {cx + 5.5},{deckY - 6} {cx + 15},{deckY}"
			fill="#090a0d"
			stroke="#27272a"
			stroke-width="1"
		/>

		<!-- Air/Fuel Charge Fill (Intake & Compression) -->
		{#if st.chargeIntensity > 0.02}
			<rect
				x={cx - 14.5}
				y={deckY}
				width="29"
				height={Math.max(0, st.pistonTopY - deckY)}
				fill="#38bdf8"
				opacity={st.chargeIntensity}
			/>
		{/if}

		<!-- Combustion Power Stroke Glow -->
		{#if st.combustionIntensity > 0.02}
			<rect
				x={cx - 14.5}
				y={deckY - 4}
				width="29"
				height={Math.max(0, st.pistonTopY - deckY + 4)}
				fill="url(#combustion-flame)"
				opacity={st.combustionIntensity}
			/>
		{/if}

		<!-- Exhaust Scavenging Gas Fill -->
		{#if st.exhaustIntensity > 0.02}
			<rect
				x={cx - 14.5}
				y={deckY}
				width="29"
				height={Math.max(0, st.pistonTopY - deckY)}
				fill="#71717a"
				opacity={st.exhaustIntensity * 0.35}
			/>
		{/if}

		<!-- Valve Springs (Compressing visually as valves lift) -->
		<line
			x1={cx - 7.5}
			y1={headTopY - 6}
			x2={cx - 7.5}
			y2={headTopY + 4 + inValveDrop * 0.6}
			stroke="#71717a"
			stroke-width="3.2"
			stroke-dasharray="1.4 1.2"
		/>
		<line
			x1={cx + 7.5}
			y1={headTopY - 6}
			x2={cx + 7.5}
			y2={headTopY + 4 + exValveDrop * 0.6}
			stroke="#71717a"
			stroke-width="3.2"
			stroke-dasharray="1.4 1.2"
		/>

		<!-- Intake Poppet Valve (Left — Represents Dual Intake Valves) -->
		<g transform="translate({cx - 7.5}, {inValveDrop})">
			<line x1="0" y1={headTopY - 3} x2="0" y2={deckY - 1} stroke="#a1a1aa" stroke-width="1.3" />
			<line
				x1="-3.8"
				y1={deckY - 1}
				x2="3.8"
				y2={deckY - 1}
				stroke={st.intakeLift > 0.1 ? '#38bdf8' : '#e4e4e7'}
				stroke-width="1.8"
				stroke-linecap="round"
			/>
		</g>

		<!-- Exhaust Poppet Valve (Right — Represents Dual Exhaust Valves) -->
		<g transform="translate({cx + 7.5}, {exValveDrop})">
			<line x1="0" y1={headTopY - 3} x2="0" y2={deckY - 1} stroke="#a1a1aa" stroke-width="1.3" />
			<line
				x1="-3.8"
				y1={deckY - 1}
				x2="3.8"
				y2={deckY - 1}
				stroke={st.exhaustLift > 0.1 ? '#fb923c' : '#e4e4e7'}
				stroke-width="1.8"
				stroke-linecap="round"
			/>
		</g>

		<!-- Center Spark Plug (Pent-Roof Apex) -->
		<g transform="translate({cx}, {headTopY - 15})">
			<rect x="-1.8" y="0" width="3.6" height="8" rx="0.8" fill="#e4e4e7" />
			<rect x="-2.6" y="8" width="5.2" height="6" fill="#52525b" />
			<line x1="0" y1="14" x2="0" y2="21.5" stroke="#a1a1aa" stroke-width="1.2" />

			{#if st.isSparking}
				<g filter="url(#spark-bloom)">
					<circle cx="0" cy="22.5" r="4.5" fill="#ff4500" opacity="0.9" />
					<circle cx="0" cy="22.5" r="2" fill="#fff7ed" />
					<path
						d="M -4.5 20.5 L -1.5 22.5 L -4.5 25.5 M 4.5 20.5 L 1.5 22.5 L 4.5 25.5"
						stroke="#fed7aa"
						stroke-width="1.1"
						stroke-linecap="round"
					/>
				</g>
			{/if}
		</g>

		<!-- Connecting Rod -->
		<line
			x1={cx}
			y1={st.wristY}
			x2={cx + st.pinDx}
			y2={crankCenterY + st.pinDy}
			stroke="#71717a"
			stroke-width="3.8"
			stroke-linecap="round"
		/>
		<line
			x1={cx}
			y1={st.wristY}
			x2={cx + st.pinDx}
			y2={crankCenterY + st.pinDy}
			stroke="#d4d4d8"
			stroke-width="1.1"
			stroke-linecap="round"
		/>

		<!-- Crankshaft Counterweight Throw & Crankpin -->
		<line
			x1={cx}
			y1={crankCenterY}
			x2={cx + st.pinDx}
			y2={crankCenterY + st.pinDy}
			stroke="#52525b"
			stroke-width="5.2"
			stroke-linecap="round"
		/>
		<circle cx={cx} cy={crankCenterY} r="2.8" fill="#27272a" stroke="#71717a" stroke-width="1" />
		<circle
			cx={cx + st.pinDx}
			cy={crankCenterY + st.pinDy}
			r="2.6"
			fill="#e4e4e7"
			stroke="#18181b"
			stroke-width="0.9"
		/>

		<!-- Forged 3S-GTE Piston with Compression & Oil Control Rings -->
		<g transform="translate({cx - pistonWidth / 2}, {st.pistonTopY})">
			<rect
				x="0"
				y="0"
				width={pistonWidth}
				height={pistonHeight}
				rx="2"
				fill="url(#piston-metal)"
				stroke="#27272a"
				stroke-width="0.9"
			/>
			<line x1="1" y1="3.6" x2={pistonWidth - 1} y2="3.6" stroke="#18181b" stroke-width="1.1" />
			<line x1="1" y1="6.4" x2={pistonWidth - 1} y2="6.4" stroke="#18181b" stroke-width="1.1" />
			<circle cx={pistonWidth / 2} cy="11.5" r="2.8" fill="#27272a" stroke="#52525b" stroke-width="0.9" />
		</g>

		<!-- Cylinder Number (#1 - #4) -->
		<text
			x={cx}
			y={crankCenterY + 34}
			text-anchor="middle"
			class="cyl-num"
			class:cyl-firing={st.isSparking}
		>
			#{cyl.id}
		</text>
	{/each}

	<!-- ==================== BOTTOM TELEMETRY & STATUS INDICATORS ==================== -->
	<!-- RPM Readout -->
	<text x={x - 74} y={y + 152} text-anchor="middle" class="rpm-readout">
		{Math.round(rpm)} <tspan class="rpm-unit">RPM</tspan>
	</text>

	<!-- T-VIS 8-Runner Butterfly Status Lamp -->
	<g transform="translate({x - 6}, {y + 148})">
		<rect
			x="-26"
			y="-8.5"
			width="52"
			height="16"
			rx="2"
			fill={isTvisOpen ? '#1a2e05' : '#121316'}
			stroke={isTvisOpen ? '#84cc16' : '#27272a'}
			stroke-width="1"
		/>
		<text
			x="0"
			y="0.5"
			text-anchor="middle"
			dominant-baseline="central"
			class="status-lamp"
			class:tvis-active={isTvisOpen}
		>
			{isTvisOpen ? 'TVIS 8-RUN' : 'TVIS 4-RUN'}
		</text>
	</g>

	<!-- 5th Cold-Start Injector Status Lamp -->
	<g transform="translate({x + 68}, {y + 148})">
		<rect
			x="-40"
			y="-8.5"
			width="80"
			height="16"
			rx="2"
			fill={isColdStartActive ? '#082f49' : '#121316'}
			stroke={isColdStartActive ? '#38bdf8' : '#27272a'}
			stroke-width="1"
		/>
		<text
			x="0"
			y="0.5"
			text-anchor="middle"
			dominant-baseline="central"
			class="status-lamp"
			class:csi-active={isColdStartActive}
		>
			COLD START
		</text>
	</g>
</g>

<style>
	.st185-engine-viz {
		font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
			sans-serif;
		user-select: none;
	}

	.title-text {
		fill: #d9f99d;
		font-size: 10.5px;
		font-weight: 800;
		font-style: italic;
		letter-spacing: 0.13em;
	}

	.plenum-label {
		fill: #71717a;
		font-size: 7px;
		font-weight: 800;
		letter-spacing: 0.18em;
	}

	.tvis-subtag {
		fill: #71717a;
		font-size: 6.5px;
		font-weight: 800;
		letter-spacing: 0.1em;
	}

	.turbo-tag {
		fill: #a1a1aa;
		font-size: 7.5px;
		font-weight: 800;
		letter-spacing: 0.1em;
	}

	.turbo-subtag {
		fill: #52525b;
		font-size: 5.2px;
		font-weight: 800;
		letter-spacing: 0.08em;
	}

	.cyl-num {
		fill: #a3e635;
		font-size: 9.5px;
		font-weight: 800;
		font-style: italic;
		opacity: 0.85;
		transition: fill 0.08s ease;
	}

	.cyl-firing {
		fill: #ff5500;
		filter: drop-shadow(0 0 4px rgba(255, 85, 0, 0.9));
	}

	.rpm-readout {
		fill: #ecfccb;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 12px;
		font-weight: 700;
		font-variant-numeric: tabular-nums;
	}

	.rpm-unit {
		fill: #a3e635;
		font-size: 8px;
		font-weight: 700;
	}

	.status-lamp {
		fill: #3f3f46;
		font-size: 7.2px;
		font-weight: 800;
		letter-spacing: 0.09em;
		transition: fill 0.2s ease;
	}

	.tvis-active {
		fill: #a3e635;
		filter: drop-shadow(0 0 4px rgba(163, 230, 53, 0.8));
	}

	.csi-active {
		fill: #38bdf8;
		filter: drop-shadow(0 0 4px rgba(56, 189, 248, 0.85));
	}
</style>