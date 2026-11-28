<script module lang="ts">
	import type { ComponentProps } from 'svelte';
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import GearIndicator from './GearIndicator.svelte';

	const { Story } = defineMeta({
		title: 'Dashboard/GearIndicator',
		component: GearIndicator,
		tags: ['autodocs'],
		argTypes: {
			gear: {
				control: { type: 'select' },
				options: ['R', 'N', 1, 2, 3, 4, 5]
			},
			classic: {
				control: 'boolean'
			}
		},
		args: {
			x: 33,
			y: 30,
			gear: 'N',
			classic: false
		}
	});
</script>

{#snippet template(args: ComponentProps<typeof GearIndicator>)}
	<svg width="400" height="460" viewBox="0 0 400 460">
		<GearIndicator {...args} />
	</svg>
{/snippet}

<Story name="Neutral" args={{ gear: 'N', classic: false }} {template} />

<Story name="First Gear" args={{ gear: 1, classic: false }} {template} />

<Story name="Reverse Classic" args={{ gear: 'R', classic: true }} {template} />

<Story name="Fifth Classic" args={{ gear: 5, classic: true }} {template} />
