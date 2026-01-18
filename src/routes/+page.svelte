<div class="hero">
	<div class="container">
		<h1>Mission Prep System Comparison</h1>
		<p class="subtitle">Explore two different approaches to preparing short-term missionaries</p>
		
		<div class="cards">
			<a href="/learning" class="approach-card learning">
				<div class="icon">📚</div>
				<h2>Learning System Approach</h2>
				<p>Sequential, progressive curriculum with modules that build on each other. Participants complete courses before arrival.</p>
				<ul class="features">
					<li>Structured learning path</li>
					<li>Progress tracking</li>
					<li>Prerequisites & unlocking</li>
					<li>Completion certificates</li>
				</ul>
				<div class="cta">Explore Learning System →</div>
			</a>

			<a href="/toolbox" class="approach-card toolbox">
				<div class="icon">🧰</div>
				<h2>Resource Toolbox Approach</h2>
				<p>On-demand resource library for just-in-time learning. Access tools when you need them in the field.</p>
				<ul class="features">
					<li>Quick-access resources</li>
					<li>Context-aware suggestions</li>
					<li>Contact integration</li>
					<li>Field-ready tools</li>
				</ul>
				<div class="cta">Explore Resource Toolbox →</div>
			</a>
		</div>

		<div class="comparison">
			<h2>Key Differences</h2>
			<div class="comparison-grid">
				<div class="comparison-item">
					<h3>Learning System</h3>
					<p><strong>Use Case:</strong> Pre-arrival preparation, systematic training</p>
					<p><strong>Flow:</strong> Linear, sequential, gated</p>
					<p><strong>Goal:</strong> Complete before departure</p>
				</div>
				<div class="comparison-item">
					<h3>Resource Toolbox</h3>
					<p><strong>Use Case:</strong> In-field support, ongoing reference</p>
					<p><strong>Flow:</strong> Non-linear, search-based, open</p>
					<p><strong>Goal:</strong> Use throughout ministry</p>
				</div>
			</div>
		</div>
	</div>
</div>

<style>
	.hero {
		min-height: calc(100vh - 120px);
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.container {
		max-width: 1200px;
		margin: 0 auto;
		padding: 2rem;
	}

	h1 {
		font-size: 3rem;
		font-weight: 800;
		text-align: center;
		color: white;
		margin-bottom: 1rem;
		text-shadow: 0 2px 20px rgba(0, 0, 0, 0.2);
	}

	.subtitle {
		font-size: 1.25rem;
		text-align: center;
		color: rgba(255, 255, 255, 0.9);
		margin-bottom: 3rem;
		font-weight: 300;
	}

	.cards {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
		gap: 2rem;
		margin-bottom: 4rem;
	}

	.approach-card {
		background: white;
		border-radius: 20px;
		padding: 2.5rem;
		text-decoration: none;
		color: inherit;
		transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
		box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
		display: flex;
		flex-direction: column;
		position: relative;
		overflow: hidden;
	}

	.approach-card::before {
		content: '';
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		height: 4px;
		background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
		transform: scaleX(0);
		transition: transform 0.3s;
	}

	.approach-card:hover::before {
		transform: scaleX(1);
	}

	.approach-card:hover {
		transform: translateY(-8px);
		box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
	}

	.icon {
		font-size: 4rem;
		margin-bottom: 1.5rem;
		line-height: 1;
	}

	.approach-card h2 {
		font-size: 1.75rem;
		margin-bottom: 1rem;
		font-weight: 700;
		color: #2d3748;
	}

	.approach-card > p {
		color: #4a5568;
		line-height: 1.6;
		margin-bottom: 1.5rem;
		flex: 1;
	}

	.features {
		list-style: none;
		margin-bottom: 2rem;
	}

	.features li {
		padding: 0.5rem 0;
		color: #4a5568;
		position: relative;
		padding-left: 1.5rem;
	}

	.features li::before {
		content: '✓';
		position: absolute;
		left: 0;
		color: #48bb78;
		font-weight: bold;
	}

	.cta {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		padding: 1rem;
		border-radius: 12px;
		text-align: center;
		font-weight: 600;
		transition: all 0.2s;
	}

	.approach-card:hover .cta {
		transform: scale(1.02);
		box-shadow: 0 8px 20px rgba(102, 126, 234, 0.4);
	}

	.comparison {
		background: rgba(255, 255, 255, 0.95);
		border-radius: 20px;
		padding: 2.5rem;
		backdrop-filter: blur(10px);
	}

	.comparison h2 {
		font-size: 2rem;
		font-weight: 700;
		text-align: center;
		margin-bottom: 2rem;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.comparison-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
		gap: 2rem;
	}

	.comparison-item {
		padding: 1.5rem;
		background: #f7fafc;
		border-radius: 12px;
	}

	.comparison-item h3 {
		font-size: 1.25rem;
		font-weight: 700;
		margin-bottom: 1rem;
		color: #2d3748;
	}

	.comparison-item p {
		color: #4a5568;
		margin-bottom: 0.75rem;
		line-height: 1.6;
	}

	.comparison-item strong {
		color: #2d3748;
		font-weight: 600;
	}

	@media (max-width: 768px) {
		h1 {
			font-size: 2rem;
		}

		.subtitle {
			font-size: 1rem;
		}

		.cards {
			grid-template-columns: 1fr;
		}

		.comparison {
			padding: 1.5rem;
		}
	}
</style>
