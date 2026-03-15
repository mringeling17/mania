<script lang="ts">
	let { children } = $props();
</script>

<svelte:head>
	<title>MANIA | STUDIO</title>
</svelte:head>

{@render children()}

<style>
	:global(*) {
		margin: 0;
		padding: 0;
		box-sizing: border-box;
	}

	:global(:root) {
		--yellow: #E8FF00;
		--yellow-dim: #E8FF0033;
		--fire-orange: #FF6B35;
		--fire-red: #E63946;
		--fire-deep: #9B2226;
		--black: #0A0A0A;
		--dark: #111111;
		--dark-card: #1A1A1A;
		--grey: #2A2A2A;
		--text: #E0E0E0;
		--text-dim: #888888;

		--font-display: 'Bebas Neue', sans-serif;
		--font-body: 'Space Mono', monospace;
	}

	:global(html) {
		scroll-behavior: smooth;
	}

	:global(body) {
		background-color: var(--black);
		color: var(--text);
		font-family: var(--font-body);
		overflow-x: hidden;
		cursor: default;
	}

	:global(::selection) {
		background: var(--yellow);
		color: var(--black);
	}

	:global(a) {
		color: var(--yellow);
		text-decoration: none;
		transition: opacity 0.2s;
	}

	:global(a:hover) {
		opacity: 0.7;
	}
</style>
