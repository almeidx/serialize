<script lang="ts">
	import "@fontsource-variable/atkinson-hyperlegible-mono";
	import "@fontsource-variable/atkinson-hyperlegible-next";
	import sansFont from "@fontsource-variable/atkinson-hyperlegible-next/files/atkinson-hyperlegible-next-latin-wght-normal.woff2?url";
	import "../app.css";

	let { children } = $props();
</script>

<svelte:head>
	<link rel="preload" href={sansFont} as="font" type="font/woff2" crossorigin="anonymous" />
</svelte:head>

{@render children()}
