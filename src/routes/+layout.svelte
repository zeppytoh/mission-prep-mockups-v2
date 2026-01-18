<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
	import { page } from '$app/stores';

	let { children } = $props();
	
	const approaches = [
		{ path: '/learning', label: 'Learning System' },
		{ path: '/toolbox', label: 'Resource Toolbox' }
	];
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="app">
	<header>
		<div class="container">
			<h1>Mission Prep Mockups</h1>
			<nav>
				<a href="/" class:active={$page.url.pathname === '/'}>Home</a>
				{#each approaches as approach}
					<a href={approach.path} class:active={$page.url.pathname.startsWith(approach.path)}>
						{approach.label}
					</a>
				{/each}
			</nav>
		</div>
	</header>

	<main>
		{@render children()}
	</main>
</div>

<style>
	:global(*) {
		margin: 0;
		padding: 0;
		box-sizing: border-box;
	}

	:global(body) {
		font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		min-height: 100vh;
	}

	.app {
		min-height: 100vh;
		display: flex;
		flex-direction: column;
	}

	header {
		background: rgba(255, 255, 255, 0.95);
		backdrop-filter: blur(10px);
		box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
		position: sticky;
		top: 0;
		z-index: 100;
	}

	.container {
		max-width: 1200px;
		margin: 0 auto;
		padding: 1.5rem 2rem;
	}

	h1 {
		font-size: 1.5rem;
		font-weight: 700;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
		margin-bottom: 1rem;
	}

	nav {
		display: flex;
		gap: 1rem;
		flex-wrap: wrap;
	}

	nav a {
		padding: 0.5rem 1.25rem;
		border-radius: 50px;
		text-decoration: none;
		color: #4a5568;
		font-weight: 500;
		transition: all 0.2s;
		border: 2px solid transparent;
	}

	nav a:hover {
		background: #f7fafc;
		color: #667eea;
	}

	nav a.active {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		border-color: transparent;
	}

	main {
		flex: 1;
		padding: 2rem;
	}

	@media (max-width: 768px) {
		.container {
			padding: 1rem;
		}

		h1 {
			font-size: 1.25rem;
		}

		main {
			padding: 1rem;
		}
	}
</style>
