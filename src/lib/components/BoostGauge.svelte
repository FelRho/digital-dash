<script lang="ts">
	let {
		x = 220,
		y = 220,
		boost = 0.0, // in bar (e.g., -0.8 vacuum to +1.6 boost)
		peakBoost = null // optional peak hold marker in bar
	}: {
		x?: number;
		y?: number;
		boost: number;
		peakBoost?: number | null;
	} = $props();

	const minBoost = -0.8; // Vacuum (-0.8 bar)
	const maxBoost = 1.6; // Max boost (+1.6 bar)
	const redlineStart = 1.1; // Overboost warning zone start (like 7k RPM redline)

	const radius = 200;
	const tickOuterR = 172;
	const tickMajorInnerR = 154;
	const tickMinorInnerR = 162;
	const labelR = 132;
	const pointerLength = 156;

	// Sweep angle matching your speedometer & tachometer (~250° total sweep)
	// 0.0 bar sits slightly left of top-center (~ -25° from 12 o'clock)
	const startAngle = -135; // -0.8 bar (bottom-left, matching 0 km/h & 0 RPM)
	const endAngle = 115; // +1.6 bar (bottom-right, matching 260 km/h & 9 RPM)
	const totalSweep = endAngle - startAngle;

	// Generate ticks every 0.1 bar
	const allSteps = Array.from({ length: 25 }, (_, i) => Number((minBoost + i * 0.1).toFixed(1)));
	const labeledValues = [-0.8, -0.4, 0.0, 0.4, 0.8, 1.2, 1.6];

	/**
	 * Maps boost pressure (bar) to SVG angle (0° = 12 o'clock, negative = left, positive = right)
	 */
	function boostToAngle(val: number): number {
		const clamped = Math.min(maxBoost, Math.max(minBoost, val));
		const t = (clamped - minBoost) / (maxBoost - minBoost);
		return startAngle + t * totalSweep;
	}

	/**
	 * Converts clock-based angle (0° = top, 90° = right) to SVG cartesian coordinates
	 */
	function clockToCartesian(cx: number, cy: number, r: number, clockDeg: number) {
		const rad = ((clockDeg - 90) * Math.PI) / 180;
		return {
			x: cx + r * Math.cos(rad),
			y: cy + r * Math.sin(rad)
		};
	}

	/**
	 * Builds the redline overboost arc (1.1 bar to 1.6 bar) like the 7–9k RPM band
	 */
	function createArcPath(cx: number, cy: number, r: number, fromVal: number, toVal: number) {
		const a1 = boostToAngle(fromVal);
		const a2 = boostToAngle(toVal);
		const p1 = clockToCartesian(cx, cy, r, a1);
		const p2 = clockToCartesian(cx, cy, r, a2);
		const largeArc = Math.abs(a2 - a1) > 180 ? 1 : 0;
		return `M ${p1.x} ${p1.y} A ${r} ${r} 0 ${largeArc} 1 ${p2.x} ${p2.y}`;
	}

	let needleAngle = $derived(boostToAngle(boost));
	let peakAngle = $derived(peakBoost !== null ? boostToAngle(peakBoost) : null);
	let isPositiveBoost = $derived(boost > 0.02);
	let isOverboost = $derived(boost >= redlineStart);

	let redlineArcPath = $derived(
		createArcPath(x, y, (tickOuterR + tickMajorInnerR) / 2, redlineStart, maxBoost)
	);

	function formatLabel(val: number): string {
		if (val === 0) return '0';
		return val > 0 ? `${val.toFixed(1)}` : `${val.toFixed(1)}`;
	}
</script>

<defs>
	<!-- Outer Bezel matching ST185 Hooded Cluster Trim -->
	<linearGradient id="st185-bezel" x1="0%" y1="0%" x2="0%" y2="100%">
		<stop offset="0%" stop-color="#3f3f46" />
		<stop offset="30%" stop-color="#18181b" />
		<stop offset="85%" stop-color="#09090b" />
		<stop offset="100%" stop-color="#27272a" />
	</linearGradient>

	<!-- Matte Charcoal Dial with Signature 90s Toyota Lime-Green Backlight Glow -->
	<radialGradient id="st185-green-glow" cx="50%" cy="32%" r="62%">
		<stop offset="0%" stop-color="#4d7c0f" stop-opacity="0.48" />
		<stop offset="48%" stop-color="#365314" stop-opacity="0.22" />
		<stop offset="85%" stop-color="#121417" stop-opacity="0.95" />
		<stop offset="100%" stop-color="#0a0b0d" stop-opacity="1" />
	</radialGradient>

	<!-- Glowing Orange-Red Backlit Needle Gradient -->
	<linearGradient id="st185-needle-grad" x1="0%" y1="100%" x2="0%" y2="0%">
		<stop offset="0%" stop-color="#ea580c" />
		<stop offset="55%" stop-color="#ff4d00" />
		<stop offset="100%" stop-color="#ffedd5" />
	</linearGradient>

	<!-- Soft Green Phosphor Glow for Ticks & Numbers -->
	<filter id="green-backlight" x="-20%" y="-20%" width="140%" height="140%">
		<feGaussianBlur stdDeviation="1.4" result="blur" />
		<feMerge>
			<feMergeNode in="blur" />
			<feMergeNode in="SourceGraphic" />
		</feMerge>
	</filter>

	<!-- Warm Orange Glow for the Illuminated Needle -->
	<filter id="needle-glow" x="-35%" y="-35%" width="170%" height="170%">
		<feDropShadow dx="0" dy="0" stdDeviation="3" flood-color="#ff4500" flood-opacity="0.85" />
		<feDropShadow dx="0" dy="3" stdDeviation="2.5" flood-color="#000000" flood-opacity="0.8" />
	</filter>
</defs>

<g class="st185-boost-gauge">
	<!-- Outer Bezel & Matte Black Base -->
	<circle cx={x} cy={y} r={radius} fill="#0c0d0f" stroke="url(#st185-bezel)" stroke-width="9" />
	<!-- Signature Green Backlight Wash -->
	<circle cx={x} cy={y} r={radius - 5} fill="url(#st185-green-glow)" />
	<!-- Subtle Inner Bezel Lip -->
	<circle
		cx={x}
		cy={y}
		r={radius - 6}
		fill="none"
		stroke="#3f3f46"
		stroke-width="1"
		opacity="0.55"
	/>

	<!-- ==================== TACHOMETER-STYLE REDLINE BAND (1.1 – 1.6 bar) ==================== -->
	<path
		d={redlineArcPath}
		fill="none"
		stroke="#ef4444"
		stroke-width="14"
		opacity="0.28"
	/>
	<path
		d={createArcPath(x, y, tickOuterR - 1, redlineStart, maxBoost)}
		fill="none"
		stroke="#ef4444"
		stroke-width="2.5"
	/>

	<!-- ==================== TICK MARKS & NUMERALS ==================== -->
	<g filter="url(#green-backlight)">
		{#each allSteps as val}
			{@const angle = boostToAngle(val)}
			{@const isMajor = Math.round(val * 10) % 2 === 0}
			{@const isZero = val === 0}
			{@const isRed = val >= redlineStart}
			{@const rIn = isZero ? tickMajorInnerR - 4 : isMajor ? tickMajorInnerR : tickMinorInnerR}
			{@const p1 = clockToCartesian(x, y, rIn, angle)}
			{@const p2 = clockToCartesian(x, y, tickOuterR, angle)}

			<line
				x1={p1.x}
				y1={p1.y}
				x2={p2.x}
				y2={p2.y}
				stroke={isRed ? '#f87171' : isZero ? '#bef264' : '#ecfccb'}
				stroke-width={isZero ? '3' : isMajor ? '2.2' : '1.2'}
				stroke-linecap="butt"
				opacity={isMajor ? 0.95 : 0.75}
			/>
		{/each}

		<!-- Major Scale Numerals -->
		{#each labeledValues as val}
			{@const angle = boostToAngle(val)}
			{@const pos = clockToCartesian(x, y, labelR, angle)}
			{@const isRed = val >= redlineStart}
			{@const isZero = val === 0}
			<text
				x={pos.x}
				y={pos.y}
				text-anchor="middle"
				dominant-baseline="central"
				class="scale-numeral"
				class:numeral-red={isRed}
				class:numeral-zero={isZero}
			>
				{formatLabel(val)}
			</text>
		{/each}
	</g>

	<!-- ==================== MECHANICAL ODOMETER-STYLE READOUT WINDOW ==================== -->
	<g transform="translate({x - 36}, {y - 68})">
		<!-- Recessed Drum Housing (inspired by ST185 odometer window) -->
		<rect
			x="0"
			y="0"
			width="72"
			height="22"
			rx="2.5"
			fill="#090a0c"
			stroke="#52525b"
			stroke-width="1.2"
		/>
		<!-- Subtle Vertical Drum Dividers -->
		<line x1="24" y1="1" x2="24" y2="21" stroke="#27272a" stroke-width="1" />
		<line x1="48" y1="1" x2="48" y2="21" stroke="#27272a" stroke-width="1" />
		<!-- Digital Drum Value -->
		<text
			x="36"
			y="12"
			text-anchor="middle"
			dominant-baseline="central"
			class="odo-text"
			class:odo-overboost={isOverboost}
		>
			{boost >= 0 ? `+${boost.toFixed(2)}` : boost.toFixed(2)}
		</text>
	</g>

	<!-- Unit Label ("bar" styled like "km/h" on your speedometer) -->
	<text x={x} y={y + 88} text-anchor="middle" class="unit-label">bar</text>

	<!-- ==================== ST185 "TURBO" INDICATOR LAMP (like ECONOMY / TURBO light) ==================== -->
	<g transform="translate({x}, {y + 58})">
		<rect
			x="-30"
			y="-9"
			width="60"
			height="17"
			rx="2"
			fill={isOverboost ? '#450a0a' : isPositiveBoost ? '#1a2e05' : '#121316'}
			stroke={isOverboost ? '#ef4444' : isPositiveBoost ? '#84cc16' : '#27272a'}
			stroke-width="1"
		/>
		<text
			x="0"
			y="0.5"
			text-anchor="middle"
			dominant-baseline="central"
			class="turbo-lamp"
			class:lamp-active={isPositiveBoost && !isOverboost}
			class:lamp-warning={isOverboost}
		>
			TURBO
		</text>
	</g>

	<!-- Optional Peak-Hold Marker Tick on Outer Rim -->
	{#if peakAngle !== null}
		{@const pk1 = clockToCartesian(x, y, tickOuterR + 2, peakAngle)}
		{@const pk2 = clockToCartesian(x, y, tickOuterR + 9, peakAngle)}
		<line
			x1={pk1.x}
			y1={pk1.y}
			x2={pk2.x}
			y2={pk2.y}
			stroke="#fb923c"
			stroke-width="2.5"
			stroke-linecap="round"
		/>
	{/if}

	<!-- ==================== GLOWING ORANGE-RED NEEDLE ==================== -->
	<g
		class="needle-group"
		style="transform: rotate({needleAngle}deg); transform-origin: {x}px {y}px;"
		filter="url(#needle-glow)"
	>
		<!-- Long slender needle pointing straight up at 0deg -->
		<polygon
			points="{x - 2.2},{y + 18} {x - 0.9},{y - pointerLength} {x + 0.9},{y - pointerLength} {x + 2.2},{y + 18}"
			fill="url(#st185-needle-grad)"
		/>
		<!-- Bright White-Orange Core Filament -->
		<line
			x1={x}
			y1={y - 18}
			x2={x}
			y2={y - pointerLength + 3}
			stroke="#fff7ed"
			stroke-width="0.9"
			opacity="0.9"
		/>
	</g>

	<!-- ==================== LARGE MATTE-BLACK TOYOTA CENTER CAP ==================== -->
	<circle cx={x} cy={y} r="28" fill="#0d0e11" stroke="#27272a" stroke-width="1.5" />
	<circle cx={x} cy={y} r="22" fill="#121317" stroke="#1f2128" stroke-width="1" />
</g>

<style>
	.st185-boost-gauge {
		font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
			sans-serif;
		user-select: none;
	}

	.scale-numeral {
		fill: #f7fee7;
		font-size: 16px;
		font-weight: 800;
		font-style: italic;
		letter-spacing: -0.02em;
		font-variant-numeric: tabular-nums;
	}

	.numeral-zero {
		fill: #bef264;
	}

	.numeral-red {
		fill: #fca5a5;
	}

	.odo-text {
		fill: #ecfccb;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 13.5px;
		font-weight: 700;
		letter-spacing: 0.08em;
		font-variant-numeric: tabular-nums;
	}

	.odo-overboost {
		fill: #fca5a5;
	}

	.unit-label {
		fill: #d9f99d;
		font-size: 13px;
		font-weight: 700;
		font-style: italic;
		letter-spacing: 0.04em;
		opacity: 0.9;
	}

	.turbo-lamp {
		fill: #3f3f46;
		font-size: 9.5px;
		font-weight: 800;
		letter-spacing: 0.18em;
		transition: fill 0.15s ease;
	}

	.lamp-active {
		fill: #a3e635;
		filter: drop-shadow(0 0 4px rgba(163, 230, 53, 0.8));
	}

	.lamp-warning {
		fill: #f87171;
		filter: drop-shadow(0 0 5px rgba(248, 113, 113, 0.9));
	}

	.needle-group {
		will-change: transform;
		transition: transform 0.12s cubic-bezier(0.22, 1, 0.36, 1);
	}
</style>