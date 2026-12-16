<script module lang="ts">
	import { theme } from 'sveltewind/theme';
	import { classic } from 'sveltewind/themes';

	theme.set.theme(structuredClone(classic));
</script>

<script lang="ts">
	import './layout.css';
	import favicon from '#lib/assets/favicon.svg';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

{@render children()}
