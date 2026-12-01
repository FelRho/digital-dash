<script module lang="ts">
	import type { ComponentProps } from 'svelte';
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import BoostGauge from './BoostGauge.svelte';

	const { Story } = defineMeta({
		title: 'Dashboard/BoostGauge',
		component: BoostGauge,
		tags: ['autodocs'],
		argTypes: {
			x: {
				control: { type: 'range', min: 200, max: 350, step: 10 }
			},
			y: {
				control: { type: 'range', min: 200, max: 350, step: 10 }
			},
			boost: {
				control: { type: 'range', min: -0.8, max: 1.6, step: 0.2 }
			},
			peakBoost: {
				control: { type: 'range', min: 1, max: 2, step: 0.1 }
			},
		},
		args: {
			x: 250,
			y: 250,
			boost: 1.6,
			peakBoost: 1.6
		}
	});
</script>

{#snippet template(args: ComponentProps<typeof BoostGauge>)}
	<svg width="500" height="500" viewBox="0 0 500 500">
		<BoostGauge {...args} />
	</svg>
{/snippet}


<Story name="Idle" args={{ boost: -0.8 }} {template} />
<Story name="Medium RPM" args={{ boost: 1 }} {template} />
<Story name="High RPM" args={{ boost: 1.6 }} {template} />
