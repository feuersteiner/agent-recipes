<script lang="ts">
	import { Theme } from 'bref-ui';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<Theme>
	{@render children()}
</Theme>

<style>
	:global(body) {
		margin: 0;
	}

	:global(*) {
		box-sizing: border-box;
	}
</style>
