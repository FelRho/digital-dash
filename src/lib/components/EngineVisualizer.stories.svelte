<script module lang="ts">
	import type { ComponentProps } from 'svelte';
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import EngineVisualizer from './EngineVisualizer.svelte';

	const { Story } = defineMeta({
		title: 'Dashboard/EngineVisualizer',
		component: EngineVisualizer,
		tags: ['autodocs'],
		argTypes: {
			x: {
				control: { type: 'range', min: 200, max: 350, step: 10 }
			},
			y: {
				control: { type: 'range', min: 200, max: 350, step: 10 }
			},
			rpm: {
				control: { type: 'range', min: 0, max: 7000, step: 300 }
			},
            coolantTemp: {
				control: { type: 'range', min: -15, max: 140, step: 10 }
                
            }
		},
		args: {
			x: 250,
			y: 250,
			rpm: 1500,
            coolantTemp: 90
		}
	});
</script>

{#snippet template(args: ComponentProps<typeof EngineVisualizer>)}
	<svg width="500" height="500" viewBox="0 0 500 500">
		<EngineVisualizer {...args} />
	</svg>
{/snippet}

<Story name="Idle" args={{ rpm: 980, coolantTemp: 80 }} {template} />
<Story name="Cold start" args={{ rpm: 1200, coolantTemp: 15, coldStart: true }} {template} />
<Story name="High RPM" args={{ rpm: 4500 }} {template} />

