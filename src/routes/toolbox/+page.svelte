<script lang="ts">
	let searchQuery = $state('');
	let activeCategory = $state('all');
	
	const categories = [
		{ id: 'all', name: 'All Tools', icon: '🧰' },
		{ id: 'prayer', name: 'Prayer & Spiritual', icon: '🙏', color: '#7c3aed' },
		{ id: 'communication', name: 'Communication', icon: '💬', color: '#0891b2' },
		{ id: 'followup', name: 'Follow-up', icon: '📊', color: '#f59e0b' },
		{ id: 'learning', name: 'Background', icon: '📚', color: '#059669' }
	];

	const tools = [
		{
			id: 1,
			title: 'Prayer Guides',
			description: 'Biblical foundations for relying on God in ministry',
			category: 'prayer',
			type: 'guide',
			icon: '🙏',
			color: '#7c3aed',
			time: 5,
			popular: true,
			tags: ['prayer', 'spiritual', 'preparation']
		},
		{
			id: 2,
			title: 'First Meeting Script',
			description: 'What to say and how to interact with new contacts',
			category: 'communication',
			type: 'script',
			icon: '💬',
			color: '#0891b2',
			time: 3,
			popular: true,
			tags: ['conversation', 'first-meeting', 'script']
		},
		{
			id: 3,
			title: 'Basic Japanese Phrases',
			description: 'Essential phrases for everyday conversations',
			category: 'communication',
			type: 'language',
			icon: '🗣️',
			color: '#059669',
			time: 15,
			popular: true,
			tags: ['japanese', 'language', 'phrases']
		},
		{
			id: 4,
			title: 'Post-Meeting Survey',
			description: 'Quick questionnaire to capture interaction details',
			category: 'followup',
			type: 'survey',
			icon: '📋',
			color: '#f59e0b',
			time: 2,
			tags: ['survey', 'tracking', 'follow-up']
		},
		{
			id: 5,
			title: 'Gospel Bridge Illustrations',
			description: 'Visual aids for explaining the gospel in Japanese culture',
			category: 'communication',
			type: 'script',
			icon: '🌉',
			color: '#dc2626',
			time: 10,
			tags: ['evangelism', 'gospel', 'illustration']
		},
		{
			id: 6,
			title: 'Understanding Buddhism',
			description: 'Key concepts and how they relate to Christianity',
			category: 'learning',
			type: 'article',
			icon: '☸️',
			color: '#059669',
			time: 20,
			tags: ['buddhism', 'culture', 'worldview']
		},
		{
			id: 7,
			title: 'Testimony Development',
			description: 'Craft your personal story for Japanese context',
			category: 'communication',
			type: 'guide',
			icon: '📖',
			color: '#0891b2',
			time: 12,
			tags: ['testimony', 'personal', 'story']
		},
		{
			id: 8,
			title: 'Gift-Giving Etiquette',
			description: 'Cultural guidelines for thoughtful gift exchanges',
			category: 'learning',
			type: 'article',
			icon: '🎁',
			color: '#059669',
			time: 8,
			tags: ['culture', 'gifts', 'etiquette']
		},
		{
			id: 9,
			title: 'Deep Conversation Script',
			description: 'Questions and approaches for spiritual discussions',
			category: 'communication',
			type: 'script',
			icon: '💭',
			color: '#0891b2',
			time: 7,
			popular: true,
			tags: ['conversation', 'spiritual', 'questions']
		},
		{
			id: 10,
			title: 'Prayer for Breakthrough',
			description: 'Targeted prayers for spiritual obstacles',
			category: 'prayer',
			type: 'guide',
			icon: '⚡',
			color: '#7c3aed',
			time: 3,
			tags: ['prayer', 'breakthrough', 'warfare']
		},
		{
			id: 11,
			title: 'Useful Social Media Accounts',
			description: 'Curated list of Japan ministry resources online',
			category: 'learning',
			type: 'links',
			icon: '🔗',
			color: '#6b7280',
			time: 10,
			tags: ['resources', 'social-media', 'links']
		},
		{
			id: 12,
			title: 'Follow-up Message Templates',
			description: 'Sample LINE/email messages after meetings',
			category: 'followup',
			type: 'template',
			icon: '📱',
			color: '#f59e0b',
			time: 5,
			tags: ['follow-up', 'messages', 'templates']
		}
	];

	const filteredTools = $derived(
		tools.filter(tool => {
			const matchesCategory = activeCategory === 'all' || tool.category === activeCategory;
			const matchesSearch = searchQuery === '' || 
				tool.title.toLowerCase().includes(searchQuery.toLowerCase()) ||
				tool.description.toLowerCase().includes(searchQuery.toLowerCase()) ||
				tool.tags.some(tag => tag.toLowerCase().includes(searchQuery.toLowerCase()));
			return matchesCategory && matchesSearch;
		})
	);

	const popularTools = tools.filter(t => t.popular);
	const recentTools = tools.slice(0, 4);
</script>

<svelte:head>
	<title>Resource Toolbox - Mission Prep</title>
</svelte:head>

<div class="page">
	<div class="container">
		<!-- Header with Search -->
		<div class="header">
			<div class="header-content">
				<h1>Tools for Your Ministry</h1>
				<p class="subtitle">On-demand resources when you need them</p>
			</div>
			
			<div class="search-bar">
				<span class="search-icon">🔍</span>
				<input 
					type="search" 
					placeholder="Search tools, guides, scripts..." 
					bind:value={searchQuery}
				/>
			</div>
		</div>

		<!-- Quick Access Section -->
		{#if searchQuery === ''}
			<div class="quick-access">
				<div class="section-header">
					<h2>⚡ Quick Access</h2>
					<p>Most-used tools by your team</p>
				</div>
				<div class="tools-grid compact">
					{#each popularTools as tool}
						<a href="/toolbox/tool" class="tool-card popular">
							<div class="tool-icon" style="background: {tool.color}20; color: {tool.color}">
								{tool.icon}
							</div>
							<div class="tool-content">
								<h3>{tool.title}</h3>
								<div class="tool-meta">
									<span class="time">⏱ {tool.time} min</span>
									<span class="badge popular-badge">Popular</span>
								</div>
							</div>
						</a>
					{/each}
				</div>
			</div>

			<!-- Recent Tools -->
			<div class="quick-access">
				<div class="section-header">
					<h2>🕐 Recently Used</h2>
					<p>Your last accessed tools</p>
				</div>
				<div class="tools-grid compact">
					{#each recentTools as tool}
						<a href="/toolbox/tool" class="tool-card">
							<div class="tool-icon" style="background: {tool.color}20; color: {tool.color}">
								{tool.icon}
							</div>
							<div class="tool-content">
								<h3>{tool.title}</h3>
								<div class="tool-meta">
									<span class="time">⏱ {tool.time} min</span>
								</div>
							</div>
						</a>
					{/each}
				</div>
			</div>
		{/if}

		<!-- Category Filter -->
		<div class="categories">
			{#each categories as category}
				<button
					class="category-chip"
					class:active={activeCategory === category.id}
					onclick={() => activeCategory = category.id}
				>
					<span class="category-icon">{category.icon}</span>
					<span>{category.name}</span>
					<span class="count">
						{category.id === 'all' ? tools.length : tools.filter(t => t.category === category.id).length}
					</span>
				</button>
			{/each}
		</div>

		<!-- All Tools -->
		<div class="all-tools">
			<div class="section-header">
				<h2>
					{activeCategory === 'all' ? 'All Tools' : categories.find(c => c.id === activeCategory)?.name}
				</h2>
				<p>{filteredTools.length} tool{filteredTools.length !== 1 ? 's' : ''} available</p>
			</div>
			
			{#if filteredTools.length === 0}
				<div class="empty-state">
					<div class="empty-icon">🔍</div>
					<h3>No tools found</h3>
					<p>Try adjusting your search or filters</p>
				</div>
			{:else}
				<div class="tools-grid">
					{#each filteredTools as tool}
						<a href="/toolbox/tool" class="tool-card detailed">
							<div class="card-header">
								<div class="tool-icon large" style="background: {tool.color}20; color: {tool.color}">
									{tool.icon}
								</div>
								{#if tool.popular}
									<span class="badge popular-badge">Popular</span>
								{/if}
							</div>
							<div class="tool-content">
								<h3>{tool.title}</h3>
								<p>{tool.description}</p>
								<div class="tool-meta">
									<span class="time">⏱ {tool.time} min</span>
									<span class="type">{tool.type}</span>
								</div>
							</div>
							<div class="tool-footer">
								<div class="tags">
									{#each tool.tags.slice(0, 2) as tag}
										<span class="tag">{tag}</span>
									{/each}
								</div>
								<span class="arrow">→</span>
							</div>
						</a>
					{/each}
				</div>
			{/if}
		</div>

		<!-- Bottom Navigation (Mobile) -->
		<nav class="bottom-nav">
			<a href="/toolbox" class="nav-item active">
				<div class="nav-icon">🧰</div>
				<div class="nav-label">Tools</div>
			</a>
			<a href="/toolbox" class="nav-item">
				<div class="nav-icon">👥</div>
				<div class="nav-label">Contacts</div>
			</a>
			<a href="/toolbox" class="nav-item">
				<div class="nav-icon">✏️</div>
				<div class="nav-label">Log</div>
			</a>
			<a href="/toolbox" class="nav-item">
				<div class="nav-icon">📈</div>
				<div class="nav-label">Progress</div>
			</a>
		</nav>
	</div>
</div>

<style>
	.page {
		max-width: 1200px;
		margin: 0 auto;
		padding-bottom: 100px;
	}

	.container {
		padding: 2rem;
	}

	/* Header */
	.header {
		background: white;
		border-radius: 24px;
		padding: 2.5rem;
		margin-bottom: 2rem;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
	}

	.header-content h1 {
		font-size: 2.5rem;
		font-weight: 800;
		color: #2d3748;
		margin-bottom: 0.5rem;
	}

	.subtitle {
		color: #718096;
		font-size: 1.125rem;
		margin-bottom: 2rem;
	}

	/* Search Bar */
	.search-bar {
		position: relative;
		display: flex;
		align-items: center;
		background: #f7fafc;
		border: 2px solid #e5e7eb;
		border-radius: 16px;
		padding: 0 1.25rem;
		transition: all 0.2s;
	}

	.search-bar:focus-within {
		border-color: #667eea;
		box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
	}

	.search-icon {
		font-size: 1.25rem;
		margin-right: 0.75rem;
	}

	.search-bar input {
		flex: 1;
		border: none;
		background: none;
		padding: 1rem 0;
		font-size: 1.0625rem;
		outline: none;
	}

	/* Section Header */
	.section-header {
		margin-bottom: 1.5rem;
	}

	.section-header h2 {
		font-size: 1.5rem;
		font-weight: 700;
		color: white;
		text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
		margin-bottom: 0.25rem;
	}

	.section-header p {
		color: rgba(255, 255, 255, 0.9);
		font-size: 0.9375rem;
	}

	/* Quick Access */
	.quick-access {
		margin-bottom: 2rem;
	}

	/* Categories */
	.categories {
		display: flex;
		gap: 0.75rem;
		flex-wrap: wrap;
		margin-bottom: 2rem;
		padding: 0.5rem 0;
	}

	.category-chip {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		padding: 0.75rem 1.25rem;
		background: white;
		border: 2px solid #e5e7eb;
		border-radius: 50px;
		font-weight: 600;
		color: #4a5568;
		cursor: pointer;
		transition: all 0.2s;
	}

	.category-chip:hover {
		border-color: #667eea;
		background: #f7fafc;
	}

	.category-chip.active {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		border-color: transparent;
	}

	.category-icon {
		font-size: 1.125rem;
	}

	.count {
		background: rgba(0, 0, 0, 0.1);
		padding: 0.125rem 0.5rem;
		border-radius: 10px;
		font-size: 0.8125rem;
	}

	.category-chip.active .count {
		background: rgba(255, 255, 255, 0.2);
	}

	/* Tools Grid */
	.tools-grid {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
		gap: 1.5rem;
	}

	.tools-grid.compact {
		grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
		gap: 1rem;
	}

	/* Tool Cards */
	.tool-card {
		background: white;
		border-radius: 16px;
		padding: 1.5rem;
		text-decoration: none;
		transition: all 0.3s;
		box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08);
		display: flex;
		flex-direction: column;
	}

	.tool-card:hover {
		transform: translateY(-4px);
		box-shadow: 0 8px 25px rgba(102, 126, 234, 0.15);
	}

	.tool-card.detailed {
		gap: 1rem;
	}

	.tool-card:not(.detailed) {
		flex-direction: row;
		gap: 1rem;
		align-items: center;
	}

	.card-header {
		display: flex;
		justify-content: space-between;
		align-items: flex-start;
	}

	.tool-icon {
		width: 48px;
		height: 48px;
		display: flex;
		align-items: center;
		justify-content: center;
		border-radius: 12px;
		font-size: 1.5rem;
		flex-shrink: 0;
	}

	.tool-icon.large {
		width: 56px;
		height: 56px;
		font-size: 1.75rem;
	}

	.tool-content {
		flex: 1;
	}

	.tool-content h3 {
		font-size: 1.125rem;
		font-weight: 700;
		color: #2d3748;
		margin-bottom: 0.5rem;
	}

	.tool-card.detailed .tool-content h3 {
		font-size: 1.25rem;
	}

	.tool-content p {
		color: #4a5568;
		font-size: 0.9375rem;
		line-height: 1.5;
		margin-bottom: 0.75rem;
	}

	.tool-meta {
		display: flex;
		gap: 0.75rem;
		align-items: center;
		flex-wrap: wrap;
	}

	.time, .type {
		font-size: 0.8125rem;
		color: #718096;
	}

	.type {
		text-transform: capitalize;
	}

	.badge {
		padding: 0.25rem 0.75rem;
		border-radius: 12px;
		font-size: 0.75rem;
		font-weight: 600;
	}

	.popular-badge {
		background: linear-gradient(135deg, #fbbf24 0%, #f59e0b 100%);
		color: white;
	}

	.tool-footer {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding-top: 0.75rem;
		border-top: 1px solid #e5e7eb;
	}

	.tags {
		display: flex;
		gap: 0.5rem;
		flex-wrap: wrap;
	}

	.tag {
		background: #f7fafc;
		padding: 0.25rem 0.75rem;
		border-radius: 12px;
		font-size: 0.75rem;
		color: #4a5568;
	}

	.arrow {
		color: #667eea;
		font-size: 1.25rem;
		font-weight: bold;
	}

	/* Empty State */
	.empty-state {
		text-align: center;
		padding: 4rem 2rem;
		background: white;
		border-radius: 20px;
	}

	.empty-icon {
		font-size: 4rem;
		margin-bottom: 1rem;
	}

	.empty-state h3 {
		font-size: 1.5rem;
		font-weight: 700;
		color: #2d3748;
		margin-bottom: 0.5rem;
	}

	.empty-state p {
		color: #718096;
	}

	/* Bottom Navigation */
	.bottom-nav {
		position: fixed;
		bottom: 0;
		left: 0;
		right: 0;
		background: white;
		border-top: 1px solid #e5e7eb;
		display: flex;
		justify-content: space-around;
		padding: 0.75rem 0;
		box-shadow: 0 -2px 10px rgba(0, 0, 0, 0.05);
		z-index: 100;
	}

	.nav-item {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.25rem;
		text-decoration: none;
		color: #718096;
		transition: color 0.2s;
		flex: 1;
		max-width: 120px;
	}

	.nav-item.active {
		color: #667eea;
	}

	.nav-icon {
		font-size: 1.5rem;
	}

	.nav-label {
		font-size: 0.75rem;
		font-weight: 600;
	}

	@media (max-width: 768px) {
		.header-content h1 {
			font-size: 1.875rem;
		}

		.tools-grid {
			grid-template-columns: 1fr;
		}

		.tools-grid.compact {
			grid-template-columns: 1fr;
		}
	}

	@media (min-width: 769px) {
		.bottom-nav {
			display: none;
		}
	}
</style>