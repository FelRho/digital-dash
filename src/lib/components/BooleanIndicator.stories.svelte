<script module lang="ts">
	import type { ComponentProps } from 'svelte';
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import BooleanIndicator from './BooleanIndicator.svelte';

	const { Story } = defineMeta({
		title: 'Dashboard/BooleanIndicator',
		component: BooleanIndicator,
		tags: ['autodocs'],
		argTypes: {
			active: { control: 'boolean' },
			text: { control: 'text' }
		},
		args: {
			x: 30,
			y: 45,
			active: true,
			text: 'TVIS'
		}
	});
</script>

{#snippet template(args: ComponentProps<typeof BooleanIndicator>)}
	<svg width="260" height="80" viewBox="0 0 260 80">
		<BooleanIndicator {...args} />
	</svg>
{/snippet}

<Story name="Active" args={{ active: true, text: 'TVIS' }} {template} />

<Story name="Inactive" args={{ active: false, text: 'TVIS' }} {template} />
