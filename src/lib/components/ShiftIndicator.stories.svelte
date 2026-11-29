<script module lang="ts">
	import type { ComponentProps } from 'svelte';
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import ShiftIndicator from './ShiftIndicator.svelte';

	const { Story } = defineMeta({
		title: 'Dashboard/ShiftIndicator',
		component: ShiftIndicator,
		tags: ['autodocs'],
		argTypes: {
			x: {
				control: { type: 'range', min: 200, max: 350, step: 10 }
			},
			y: {
				control: { type: 'range', min: 200, max: 350, step: 10 }
			},
			rpm: {
				control: { type: 'range', min: 0, max: 8000, step: 200 }
			},
			classic: {
				control: 'boolean'
			}
		},
		args: {
			x: 30,
			y: 45,
			rpm: 2000,
			classic: true
		}
	});
</script>

{#snippet template(args: ComponentProps<typeof ShiftIndicator>)}
	<svg width="700" height="80" viewBox="0 0 700 80">
		<ShiftIndicator {...args} />
	</svg>
{/snippet}


<Story name="Idle RPM" args={{ rpm: 800 }} {template} />
<Story name="Cruising RPM" args={{ rpm: 3000 }} {template} />
<Story name="Redline RPM" args={{ rpm: 7500 }} {template} />
