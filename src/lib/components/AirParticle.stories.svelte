<script module lang="ts">
	import type { ComponentProps } from 'svelte';
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import AirParticle from './AirParticle.svelte';

	const { Story } = defineMeta({
		title: 'Dashboard/AirParticle',
		component: AirParticle,
		tags: ['autodocs'],
		argTypes: {
			centerOffset: {
				control: { type: 'range', min: 10, max: 100, step: 5 }
			},
			outsideOffset: {
				control: { type: 'range', min: 50, max: 200, step: 10 }
			}
		},
		args: {
			x: 200,
			y: 200,
			centerOffset: 30,
			outsideOffset: 150
		}
	});
</script>

{#snippet template(args: ComponentProps<typeof AirParticle>)}
	<svg width="400" height="400" viewBox="0 0 400 400" class="rounded bg-neutral-950">
		<AirParticle {...args} />
	</svg>
{/snippet}

<Story name="Default" {template} />
