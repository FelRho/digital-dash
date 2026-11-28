<script module lang="ts">
	import type { ComponentProps } from 'svelte';
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import LineAirParticle from './LineAirParticle.svelte';

	const { Story } = defineMeta({
		title: 'Dashboard/LineAirParticle',
		component: LineAirParticle,
		tags: ['autodocs'],
		argTypes: {
			radius: {
				control: { type: 'range', min: 10, max: 100, step: 5 }
			}
		},
		args: {
			x: 200,
			y: 200,
			radius: 30
		}
	});
</script>

{#snippet template(args: ComponentProps<typeof LineAirParticle>)}
	<svg width="400" height="400" viewBox="0 0 400 400" class="rounded bg-neutral-950">
		<LineAirParticle {...args} />
	</svg>
{/snippet}

<Story name="Default" args={{ radius: 30 }} {template} />

<Story name="Wide Runner" args={{ radius: 60 }} {template} />
