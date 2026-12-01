<script lang="ts">
	let {
		x = 220,
		y = 220,
		engnineCoolant = 90,
		chargeCoolant = 35
	}: {
		x?: number;
		y?: number;
		engnineCoolant: number;
		chargeCoolant: number;
	} = $props();

	interface ScaleConfig {
		min: number;
		mid: number; // Maps to 0° (dead horizontal)
		max: number;
		majorTicks: number[];
		minorStep: number;
	}

	const engineScale: ScaleConfig = {
		min: -10,
		mid: 90,
		max: 150,
		majorTicks: [-10, 40, 90, 120, 150],
		minorStep: 10
	};

	const chargeScale: ScaleConfig = {
		min: 0,
		mid: 35,
		max: 80,
		majorTicks: [0, 20, 35, 55, 80],
		minorStep: 5
	};

	const radius = 200;
	const pointerLength = 104;

	// Ring segment dimensions
	const segOuterR = 122;
	const segInnerR = 104;

	// Offset pivots for left (Engine) and right (Charge Air) dials
	const xLeft = $derived(x - radius / 3);
	const xRight = $derived(x + radius / 3);

	const minRotation = -45;
	const maxRotation = 45;

	function getMinorTicks(scale: ScaleConfig): number[] {
		const count = Math.round((scale.max - scale.min) / scale.minorStep);
		return Array.from({ length: count + 1 }, (_, i) => scale.min + i * scale.minorStep).filter(
			(t) => !scale.majorTicks.includes(t)
		);
	}

	const engineMinorTicks = getMinorTicks(engineScale);
	const chargeMinorTicks = getMinorTicks(chargeScale);

	/**
	 * Piecewise mapping for any ScaleConfig:
	 *  scale.min -> -45° (bottom)
	 *  scale.mid ->   0° (horizontal)
	 *  scale.max -> +45° (top)
	 */
	function tempToRotation(temp: number, scale: ScaleConfig): number {
		const clamped = Math.min(scale.max, Math.max(scale.min, temp));
		if (clamped <= scale.mid) {
			const t = (clamped - scale.min) / (scale.mid - scale.min);
			return minRotation + t * (0 - minRotation);
		} else {
			const t = (clamped - scale.mid) / (scale.max - scale.mid);
			return t * maxRotation;
		}
	}

	let leftAngle = $derived(tempToRotation(engnineCoolant, engineScale));
	let rightAngle = $derived(-tempToRotation(chargeCoolant, chargeScale));

	function polarToCartesian(cx: number, cy: number, r: number, angleDeg: number) {
		const rad = (angleDeg * Math.PI) / 180;
		return {
			x: cx + r * Math.cos(rad),
			y: cy + r * Math.sin(rad)
		};
	}

	/**
	 * Builds the ring segment with the inner edge left open (no 'Z' closepath)
	 */
	function createOpenRingSegment(
		cx: number,
		cy: number,
		rInner: number,
		rOuter: number,
		side: 'left' | 'right'
	) {
		const bottomAngle = side === 'left' ? 135 : 45;
		const topAngle = side === 'left' ? 225 : -45;
		const sweepOuter = side === 'left' ? 1 : 0;

		const inBottom = polarToCartesian(cx, cy, rInner, bottomAngle);
		const outBottom = polarToCartesian(cx, cy, rOuter, bottomAngle);
		const outTop = polarToCartesian(cx, cy, rOuter, topAngle);
		const inTop = polarToCartesian(cx, cy, rInner, topAngle);

		return [
			`M ${inBottom.x} ${inBottom.y}`,
			`L ${outBottom.x} ${outBottom.y}`,
			`A ${rOuter} ${rOuter} 0 0 ${sweepOuter} ${outTop.x} ${outTop.y}`,
			`L ${inTop.x} ${inTop.y}`
		].join(' ');
	}

	/**
	 * Computes tick line & label coordinates for a given temperature & scale
	 */
	function getTickGeometry(
		cx: number,
		cy: number,
		temp: number,
		scale: ScaleConfig,
		side: 'left' | 'right',
		isMajor: boolean
	) {
		const rot = tempToRotation(temp, scale);
		const svgAngle = side === 'left' ? 180 + rot : -rot;

		const rStart = segOuterR - (isMajor ? 10 : 6);
		const rEnd = segOuterR;
		const rLabel = segOuterR - 19;

		const p1 = polarToCartesian(cx, cy, rStart, svgAngle);
		const p2 = polarToCartesian(cx, cy, rEnd, svgAngle);
		const labelPos = polarToCartesian(cx, cy, rLabel, svgAngle);

		return { x1: p1.x, y1: p1.y, x2: p2.x, y2: p2.y, lx: labelPos.x, ly: labelPos.y };
	}

	function engineTempColor(temp: number): string {
		if (temp >= 110) return '#f87171'; // Overheating warning
		if (temp <= 45) return '#60a5fa'; // Cold engine
		return '#f8fafc';
	}

	function chargeTempColor(temp: number): string {
		if (temp >= 60) return '#f87171'; // Heat-soaked charge cooler
		if (temp >= 45) return '#fbbf24'; // Warm charge air
		return '#38bdf8'; // Optimal cool WTA intercooler temp
	}

	let leftSegmentPath = $derived(createOpenRingSegment(xLeft, y, segInnerR, segOuterR, 'left'));
	let rightSegmentPath = $derived(createOpenRingSegment(xRight, y, segInnerR, segOuterR, 'right'));
</script>

<defs>
	<!-- Outer Metallic Bezel -->
	<linearGradient id="gauge-bezel" x1="0%" y1="0%" x2="100%" y2="100%">
		<stop offset="0%" stop-color="#64748b" />
		<stop offset="45%" stop-color="#1e293b" />
		<stop offset="75%" stop-color="#475569" />
		<stop offset="100%" stop-color="#0f172a" />
	</linearGradient>

	<!-- Dark Instrument Dial Face -->
	<radialGradient id="dial-bg" cx="50%" cy="45%" r="55%">
		<stop offset="0%" stop-color="#1e293b" />
		<stop offset="75%" stop-color="#0f172a" />
		<stop offset="100%" stop-color="#090d16" />
	</radialGradient>

	<!-- Coolant Ring Fill: Red (top) -> Transparent (middle) -> Blue (bottom) -->
	<linearGradient id="coolant-ring-fill" x1="0%" y1="0%" x2="0%" y2="100%">
		<stop offset="0%" stop-color="#ef4444" stop-opacity="0.85" />
		<stop offset="24%" stop-color="#ef4444" stop-opacity="0" />
		<stop offset="76%" stop-color="#3b82f6" stop-opacity="0" />
		<stop offset="100%" stop-color="#3b82f6" stop-opacity="0.85" />
	</linearGradient>

	<!-- Subtle Stroke Gradient for Ring Border -->
	<linearGradient id="coolant-ring-stroke" x1="0%" y1="0%" x2="0%" y2="100%">
		<stop offset="0%" stop-color="#f87171" stop-opacity="0.9" />
		<stop offset="30%" stop-color="#64748b" stop-opacity="0.45" />
		<stop offset="70%" stop-color="#64748b" stop-opacity="0.45" />
		<stop offset="100%" stop-color="#60a5fa" stop-opacity="0.9" />
	</linearGradient>

	<!-- Needle Hub Cap Gradient -->
	<radialGradient id="hub-cap" cx="35%" cy="35%" r="65%">
		<stop offset="0%" stop-color="#64748b" />
		<stop offset="60%" stop-color="#1e293b" />
		<stop offset="100%" stop-color="#090d16" />
	</radialGradient>

	<!-- Needle Drop Shadow -->
	<filter id="needle-shadow" x="-30%" y="-30%" width="160%" height="160%">
		<feDropShadow dx="0" dy="2" stdDeviation="2.5" flood-color="#000000" flood-opacity="0.65" />
	</filter>
</defs>

<g class="coolant-gauge">
	<!-- Outer Bezel & Dial Background -->
	<circle cx={x} cy={y} r={radius} fill="url(#dial-bg)" stroke="url(#gauge-bezel)" stroke-width="8" />
	<circle
		cx={x}
		cy={y}
		r={radius - 6}
		fill="none"
		stroke="#334155"
		stroke-width="1"
		opacity="0.6"
	/>

	<!-- Center Divider Line -->
	<line
		x1={x}
		y1={y - 108}
		x2={x}
		y2={y + 115}
		stroke="#334155"
		stroke-width="1"
		stroke-dasharray="3 4"
		opacity="0.5"
	/>

	<!-- Top Title & Celica GT-Four CS Badge -->
	<text x={x} y={y - 150} text-anchor="middle" class="gauge-title">COOLANT TEMP</text>
	<text x={x} y={y - 135} text-anchor="middle" class="car-badge">GT-FOUR • CS</text>

	<!-- ==================== LEFT: ENGINE COOLANT (-10°C .. 150°C, 90°C mid) ==================== -->
	<path
		d={leftSegmentPath}
		fill="url(#coolant-ring-fill)"
		stroke="url(#coolant-ring-stroke)"
		stroke-width="1.75"
		stroke-linecap="round"
	/>

	<!-- Minor Ticks -->
	{#each engineMinorTicks as temp}
		{@const t = getTickGeometry(xLeft, y, temp, engineScale, 'left', false)}
		<line x1={t.x1} y1={t.y1} x2={t.x2} y2={t.y2} stroke="#94a3b8" stroke-width="1" opacity="0.5" />
	{/each}

	<!-- Major Ticks & Labels -->
	{#each engineScale.majorTicks as temp}
		{@const t = getTickGeometry(xLeft, y, temp, engineScale, 'left', true)}
		{@const isMid = temp === engineScale.mid}
		<line
			x1={t.x1}
			y1={t.y1}
			x2={t.x2}
			y2={t.y2}
			stroke={isMid ? '#f8fafc' : '#cbd5e1'}
			stroke-width={isMid ? '2' : '1.5'}
		/>
		<text
			x={t.lx}
			y={t.ly}
			text-anchor="start"
			dominant-baseline="central"
			class="tick-label"
			class:tick-mid={isMid}
		>
			{temp}
		</text>
	{/each}

	<!-- Engine Coolant ISO Symbol (Thermometer in Liquid Waves) -->
	<g
		transform="translate({xLeft - 12}, {y - 44})"
		stroke={engnineCoolant >= 110 ? '#f87171' : '#94a3b8'}
		stroke-width="1.6"
		stroke-linecap="round"
		stroke-linejoin="round"
		fill="none"
	>
		<path d="M12 3v10.5" />
		<path d="M12 6h3.5M12 9h3.5M12 12h3.5" />
		<circle
			cx="12"
			cy="15.5"
			r="2.3"
			fill={engnineCoolant >= 110 ? '#ef4444' : '#f97316'}
			stroke="none"
		/>
		<circle cx="12" cy="15.5" r="2.5" />
		<path d="M4.5 16c1.5 0 2-1.2 3.2-1.2M16.3 14.8c1.2 0 1.7 1.2 3.2 1.2" />
		<path d="M3.5 19.8c2.2 0 2.8-1.4 4.5-1.4s2.3 1.4 4 1.4 2.3-1.4 4-1.4 2.3 1.4 4.5 1.4" />
	</g>

	<!-- Engine Sub-label & Digital Readout -->
	<text x={xLeft} y={y + 34} text-anchor="middle" class="sub-label">ENGINE</text>
	<text
		x={xLeft}
		y={y + 54}
		text-anchor="middle"
		fill={engineTempColor(engnineCoolant)}
		class="digital-readout"
	>
		{Math.round(engnineCoolant)}°C
	</text>

	<!-- Left Needle -->
	<g
		class="needle-group"
		style="transform: rotate({leftAngle}deg); transform-origin: {xLeft}px {y}px;"
		filter="url(#needle-shadow)"
	>
		<polygon
			points="{xLeft + 14},{y - 2.5} {xLeft - pointerLength},{y - 0.8} {xLeft - pointerLength},{y + 0.8} {xLeft + 14},{y + 2.5}"
			fill="#f97316"
		/>
		<line
			x1={xLeft + 10}
			y1={y}
			x2={xLeft - pointerLength + 2}
			y2={y}
			stroke="#fed7aa"
			stroke-width="0.75"
			opacity="0.8"
		/>
	</g>
	<!-- Left Hub Cap -->
	<circle cx={xLeft} cy={y} r="13" fill="url(#hub-cap)" stroke="#475569" stroke-width="1.5" />
	<circle cx={xLeft} cy={y} r="4" fill="#0f172a" />

	<!-- ==================== RIGHT: CHARGE AIR COOLANT (0°C .. 80°C, 35°C mid) ==================== -->
	<path
		d={rightSegmentPath}
		fill="url(#coolant-ring-fill)"
		stroke="url(#coolant-ring-stroke)"
		stroke-width="1.75"
		stroke-linecap="round"
	/>

	<!-- Minor Ticks -->
	{#each chargeMinorTicks as temp}
		{@const t = getTickGeometry(xRight, y, temp, chargeScale, 'right', false)}
		<line x1={t.x1} y1={t.y1} x2={t.x2} y2={t.y2} stroke="#94a3b8" stroke-width="1" opacity="0.5" />
	{/each}

	<!-- Major Ticks & Labels -->
	{#each chargeScale.majorTicks as temp}
		{@const t = getTickGeometry(xRight, y, temp, chargeScale, 'right', true)}
		{@const isMid = temp === chargeScale.mid}
		<line
			x1={t.x1}
			y1={t.y1}
			x2={t.x2}
			y2={t.y2}
			stroke={isMid ? '#38bdf8' : '#cbd5e1'}
			stroke-width={isMid ? '2' : '1.5'}
		/>
		<text
			x={t.lx}
			y={t.ly}
			text-anchor="end"
			dominant-baseline="central"
			class="tick-label"
			class:tick-charge-mid={isMid}
		>
			{temp}
		</text>
	{/each}

	<!-- Charge Air Water-to-Air Intercooler Symbol (Turbo Snail + WTA Core) -->
	<g
		transform="translate({xRight - 13}, {y - 44})"
		stroke={chargeCoolant >= 60 ? '#f87171' : '#38bdf8'}
		stroke-width="1.5"
		stroke-linecap="round"
		stroke-linejoin="round"
		fill="none"
	>
		<path d="M8.5 14.5a4.5 4.5 0 1 1 4.5-4.5h3.5" />
		<circle cx="8.5" cy="10" r="1.4" fill={chargeCoolant >= 60 ? '#f87171' : '#38bdf8'} />
		<rect x="16.5" y="6.5" width="6.5" height="9" rx="1.2" />
		<path d="M18.5 9h2.5M18.5 11h2.5M18.5 13h2.5" stroke-width="1.1" />
		<path d="M14.5 18.8c1.5 0 2-1.1 3.3-1.1s1.8 1.1 3.3 1.1 1.8-1.1 3.1-1.1" />
	</g>

	<!-- Charge Sub-label & Digital Readout -->
	<text x={xRight} y={y + 34} text-anchor="middle" class="sub-label">CHARGE AIR</text>
	<text
		x={xRight}
		y={y + 54}
		text-anchor="middle"
		fill={chargeTempColor(chargeCoolant)}
		class="digital-readout"
	>
		{Math.round(chargeCoolant)}°C
	</text>

	<!-- Right Needle -->
	<g
		class="needle-group"
		style="transform: rotate({rightAngle}deg); transform-origin: {xRight}px {y}px;"
		filter="url(#needle-shadow)"
	>
		<polygon
			points="{xRight - 14},{y - 2.5} {xRight + pointerLength},{y - 0.8} {xRight + pointerLength},{y + 0.8} {xRight - 14},{y + 2.5}"
			fill="#f97316"
		/>
		<line
			x1={xRight - 10}
			y1={y}
			x2={xRight + pointerLength - 2}
			y2={y}
			stroke="#fed7aa"
			stroke-width="0.75"
			opacity="0.8"
		/>
	</g>
	<!-- Right Hub Cap -->
	<circle cx={xRight} cy={y} r="13" fill="url(#hub-cap)" stroke="#475569" stroke-width="1.5" />
	<circle cx={xRight} cy={y} r="4" fill="#0f172a" />
</g>

<style>
	.coolant-gauge {
		font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
			sans-serif;
		user-select: none;
	}

	.gauge-title {
		fill: #94a3b8;
		font-size: 11px;
		font-weight: 700;
		letter-spacing: 0.16em;
	}

	.car-badge {
		fill: #f97316;
		font-size: 8.5px;
		font-weight: 800;
		letter-spacing: 0.22em;
		opacity: 0.85;
	}

	.sub-label {
		fill: #64748b;
		font-size: 9px;
		font-weight: 700;
		letter-spacing: 0.13em;
	}

	.digital-readout {
		font-size: 16px;
		font-weight: 700;
		font-variant-numeric: tabular-nums;
		transition: fill 0.3s ease;
	}

	.tick-label {
		fill: #94a3b8;
		font-size: 10px;
		font-weight: 600;
		font-variant-numeric: tabular-nums;
	}

	.tick-mid {
		fill: #f8fafc;
		font-weight: 700;
	}

	.tick-charge-mid {
		fill: #38bdf8;
		font-weight: 700;
	}

	.needle-group {
		will-change: transform;
		transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1);
	}
</style>