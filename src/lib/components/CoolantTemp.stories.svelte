<script module lang="ts">
	import type { ComponentProps } from 'svelte';
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import CoolantTemp from './CoolantTemp.svelte';

	const { Story } = defineMeta({
		title: 'Dashboard/CoolantTemp',
		component: CoolantTemp,
		tags: ['autodocs'],
		argTypes: {
			x: {
				control: { type: 'range', min: 200, max: 350, step: 10 }
			},
			y: {
				control: { type: 'range', min: 200, max: 350, step: 10 }
			},
			engnineCoolant: {
				control: { type: 'range', min: -10, max: 150, step: 10 }
			},
			chargeCoolant: {
				control: { type: 'range', min: -10, max: 150, step: 10 }
			},
		},
		args: {
			x: 250,
			y: 250,
			engnineCoolant: 60,
			chargeCoolant: 50
		}
	});
</script>

{#snippet template(args: ComponentProps<typeof CoolantTemp>)}
	<svg width="500" height="500" viewBox="0 0 500 500">
		<CoolantTemp {...args} />
	</svg>
{/snippet}


<Story name="Running when cold" args={{ engnineCoolant: 15, chargeCoolant: 15 }} {template} />
<Story name="Running on standard temp" args={{ engnineCoolant: 100, chargeCoolant: 40 }} {template} />
<Story name="Overheating engine" args={{ engnineCoolant: 150, chargeCoolant: 50 }} {template} />
<Story name="Overheating charge air cooler" args={{ engnineCoolant: 100, chargeCoolant: 80 }} {template} />
