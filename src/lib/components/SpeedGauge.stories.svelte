<script module lang="ts">
	import type { ComponentProps } from 'svelte';
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import SpeedGauge from './SpeedGauge.svelte';

	const { Story } = defineMeta({
		title: 'Dashboard/SpeedGauge',
		component: SpeedGauge,
		tags: ['autodocs'],
		argTypes: {
			value: {
				control: { type: 'range', min: 0, max: 300, step: 1 }
			},
			x: {
				control: { type: 'range', min: 200, max: 350, step: 10 }
			},
			y: {
				control: { type: 'range', min: 200, max: 350, step: 10 }
			}
		},
		args: {
			value: 100,
			x: 250,
			y: 250
		}
	});
</script>

{#snippet template(args: ComponentProps<typeof SpeedGauge>)}
	<svg width="500" height="500" viewBox="0 0 500 500">
		<SpeedGauge {...args} />
	</svg>
{/snippet}

<Story name="Idle" args={{ value: 0 }} {template} />

<Story name="Cruising" args={{ value: 100 }} {template} />

<Story name="Top Speed" args={{ value: 300 }} {template} />
