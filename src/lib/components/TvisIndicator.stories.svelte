<script module lang="ts">
	import type { ComponentProps } from 'svelte';
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import TvisIndicator from './TvisIndicator.svelte';

	const { Story } = defineMeta({
		title: 'Dashboard/TvisIndicator',
		component: TvisIndicator,
		tags: ['autodocs'],
		argTypes: {
			enabled: { control: 'boolean' }
		},
		args: {
			enabled: true,
			x: 250,
			y: 250
		}
	});
</script>

{#snippet template(args: ComponentProps<typeof TvisIndicator>)}
	<svg width="500" height="500" viewBox="0 0 500 500">
		<TvisIndicator {...args} />
	</svg>
{/snippet}

<Story name="Enabled" args={{ enabled: true }} {template} />

<Story name="Disabled" args={{ enabled: false }} {template} />
