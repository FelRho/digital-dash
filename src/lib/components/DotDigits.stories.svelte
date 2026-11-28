<script module lang="ts">
	import type { ComponentProps } from 'svelte';
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import DotDigits from './DotDigits.svelte';

	const { Story } = defineMeta({
		title: 'Dashboard/DotDigits',
		component: DotDigits,
		tags: ['autodocs'],
		argTypes: {
			gear: {
				control: { type: 'select' },
				options: ['R', 'N', 1, 2, 3, 4, 5]
			}
		},
		args: {
			x: 60,
			y: 60,
			gear: 'N'
		}
	});
</script>

{#snippet template(args: ComponentProps<typeof DotDigits>)}
	<svg width="320" height="420" viewBox="0 0 320 420" class="rounded bg-neutral-950">
		<DotDigits {...args} />
	</svg>
{/snippet}

<Story name="Neutral" args={{ gear: 'N' }} {template} />

<Story name="Reverse" args={{ gear: 'R' }} {template} />

<Story name="Third Gear" args={{ gear: 3 }} {template} />
