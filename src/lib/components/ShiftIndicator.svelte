<script lang="ts">
	let { x, y, rpm, classic }: { x: number; y: number; rpm: number; classic: boolean } = $props();

	const width = 500;
	const height = 30;
	const gap = 10;
	const redline = 7000;

	function getColor(value: number): string {
		if (value <= redline / 3) {
			return 'green';
		} else if (value <= redline / 1.5) {
			return 'orange';
		} else {
			return 'red';
		}
	}

	const flickering: boolean = $derived(rpm >= redline);
</script>

{#if classic}
	{#each Array.from({ length: redline / 1000 }) as _, index (index)}
		{@const w = width / (redline / 1000)}
		{@const avgRPM = (index + 1) * 1000 - 500}
		{@const color = rpm >= avgRPM ? getColor(avgRPM) : ''}
		<rect x={x + index * (w + gap)} {y} width={w} {height} fill={color} stroke="black" rx={10}>
			{#if flickering && color}
				<animate
					attributeName="fill"
					values="{color};black;{color}"
					dur="0.2s"
					repeatCount="indefinite"
				/>
			{/if}
		</rect>
	{/each}
{:else}
	<rect {x} {y} {width} {height} fill="black" stroke="black" />
{/if}
