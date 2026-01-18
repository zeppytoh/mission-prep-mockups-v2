<script lang="ts">
	const user = {
		name: 'Sarah Chen',
		arrivalDate: '2025-03-15',
		daysUntil: 87
	};

	const stats = {
		completed: 12,
		total: 24,
		percentage: 50,
		hoursSpent: 8.5
	};

	const tiers = [
		{
			name: 'Pre-Arrival Essentials',
			color: '#0891b2',
			completed: 8,
			total: 10,
			modules: [
				{ id: 1, title: 'Japan Cultural Foundations', completed: true, time: 15 },
				{ id: 2, title: 'Visa & Travel Logistics', completed: true, time: 10 },
				{ id: 3, title: 'Safety & Emergency Protocols', completed: true, time: 12 },
				{ id: 4, title: 'Language Survival Basics', completed: true, time: 20 },
				{ id: 5, title: 'Team Expectations', completed: true, time: 8 },
				{ id: 6, title: 'Spiritual Preparation', completed: true, time: 15 },
				{ id: 7, title: 'Cross-Cultural Communication', completed: true, time: 18 },
				{ id: 8, title: 'Understanding Buddhism & Shinto', completed: true, time: 25 },
				{ id: 9, title: 'First Week Survival Guide', completed: false, time: 10, locked: false },
				{ id: 10, title: 'Ministry Context Overview', completed: false, time: 12, locked: false }
			]
		},
		{
			name: 'Ministry Context',
			color: '#dc2626',
			completed: 3,
			total: 8,
			modules: [
				{ id: 11, title: 'Japanese Spirituality Deep Dive', completed: true, time: 30 },
				{ id: 12, title: 'Gospel Communication Strategies', completed: true, time: 25 },
				{ id: 13, title: 'Building Trust & Relationships', completed: true, time: 20 },
				{ id: 14, title: 'Your Project Specific Brief', completed: false, time: 15, locked: false },
				{ id: 15, title: 'Working with Local Churches', completed: false, time: 18, locked: true },
				{ id: 16, title: 'Evangelism Methods in Japan', completed: false, time: 22, locked: true },
				{ id: 17, title: 'Discipleship Basics', completed: false, time: 20, locked: true },
				{ id: 18, title: 'Team Ministry Dynamics', completed: false, time: 15, locked: true }
			]
		},
		{
			name: 'Ongoing Development',
			color: '#059669',
			completed: 1,
			total: 6,
			modules: [
				{ id: 19, title: 'Advanced Japanese Phrases', completed: true, time: 25 },
				{ id: 20, title: 'Cultural Nuances & Etiquette', completed: false, time: 20, locked: false },
				{ id: 21, title: 'Handling Difficult Questions', completed: false, time: 18, locked: false },
				{ id: 22, title: 'Self-Care & Spiritual Health', completed: false, time: 15, locked: false },
				{ id: 23, title: 'Testimony Development', completed: false, time: 12, locked: false },
				{ id: 24, title: 'Post-Trip Debriefing Prep', completed: false, time: 10, locked: false }
			]
		}
	];

	const nextSteps = [
		{ title: 'First Week Survival Guide', time: 10, tier: 'Pre-Arrival Essentials' },
		{ title: 'Ministry Context Overview', time: 12, tier: 'Pre-Arrival Essentials' },
		{ title: 'Your Project Specific Brief', time: 15, tier: 'Ministry Context' }
	];
</script>

<div class="page">
	<div class="container">
		<!-- Welcome Header -->
		<div class="welcome">
			<div>
				<h1>Welcome back, {user.name}!</h1>
				<p class="countdown">
					<span class="days">{user.daysUntil} days</span> until your arrival in Japan
				</p>
			</div>
			<div class="progress-circle">
				<svg viewBox="0 0 120 120">
					<circle cx="60" cy="60" r="50" fill="none" stroke="#e5e7eb" stroke-width="10" />
					<circle
						cx="60"
						cy="60"
						r="50"
						fill="none"
						stroke="url(#gradient)"
						stroke-width="10"
						stroke-dasharray="{(stats.percentage / 100) * 314} 314"
						transform="rotate(-90 60 60)"
						stroke-linecap="round"
					/>
					<defs>
						<linearGradient id="gradient" x1="0%" y1="0%" x2="100%" y2="100%">
							<stop offset="0%" style="stop-color:#667eea" />
							<stop offset="100%" style="stop-color:#764ba2" />
						</linearGradient>
					</defs>
				</svg>
				<div class="percentage">{stats.percentage}%</div>
			</div>
		</div>

		<!-- Quick Stats -->
		<div class="stats-grid">
			<div class="stat-card">
				<div class="stat-value">{stats.completed}/{stats.total}</div>
				<div class="stat-label">Modules Completed</div>
			</div>
			<div class="stat-card">
				<div class="stat-value">{stats.hoursSpent}h</div>
				<div class="stat-label">Time Invested</div>
			</div>
			<div class="stat-card">
				<div class="stat-value">{stats.total - stats.completed}</div>
				<div class="stat-label">Remaining</div>
			</div>
		</div>

		<!-- Next Steps -->
		<div class="section">
			<h2>Recommended Next Steps</h2>
			<div class="next-steps">
				{#each nextSteps as step}
					<a href="/learning/module" class="next-step-card">
						<div class="badge">{step.tier}</div>
						<h3>{step.title}</h3>
						<div class="meta">
							<span class="time">⏱ {step.time} min</span>
							<span class="arrow">→</span>
						</div>
					</a>
				{/each}
			</div>
		</div>

		<!-- Learning Tiers -->
		<div class="section">
			<h2>Your Learning Path</h2>
			{#each tiers as tier}
				<div class="tier">
					<div class="tier-header">
						<div class="tier-info">
							<h3 style="color: {tier.color}">{tier.name}</h3>
							<p>{tier.completed} of {tier.total} completed</p>
						</div>
						<div class="tier-progress">
							<div class="progress-bar">
								<div 
									class="progress-fill" 
									style="width: {(tier.completed / tier.total) * 100}%; background: {tier.color}"
								></div>
							</div>
						</div>
					</div>
					<div class="modules">
						{#each tier.modules as module}
							<a 
								href={module.locked ? null : "/learning/module"} 
								class="module-card" 
								class:completed={module.completed}
								class:locked={module.locked}
							>
								<div class="module-icon">
									{#if module.completed}
										✓
									{:else if module.locked}
										🔒
									{:else}
										📖
									{/if}
								</div>
								<div class="module-content">
									<h4>{module.title}</h4>
									<div class="module-meta">
										<span>{module.time} min</span>
										{#if module.completed}
											<span class="status completed">Completed</span>
										{:else if module.locked}
											<span class="status locked">Locked</span>
										{:else}
											<span class="status available">Available</span>
										{/if}
									</div>
								</div>
							</a>
						{/each}
					</div>
				</div>
			{/each}
		</div>
	</div>
</div>

<style>
	.page {
		max-width: 1200px;
		margin: 0 auto;
	}

	.container {
		padding: 2rem;
	}

	/* Welcome Section */
	.welcome {
		background: white;
		border-radius: 20px;
		padding: 2.5rem;
		margin-bottom: 2rem;
		display: flex;
		justify-content: space-between;
		align-items: center;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
	}

	.welcome h1 {
		font-size: 2.5rem;
		font-weight: 800;
		color: #2d3748;
		margin-bottom: 0.5rem;
	}

	.countdown {
		font-size: 1.125rem;
		color: #4a5568;
	}

	.days {
		font-weight: 700;
		font-size: 1.5rem;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.progress-circle {
		position: relative;
		width: 120px;
		height: 120px;
	}

	.progress-circle svg {
		transform: rotate(-90deg);
	}

	.percentage {
		position: absolute;
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%);
		font-size: 2rem;
		font-weight: 800;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	/* Stats Grid */
	.stats-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
		gap: 1.5rem;
		margin-bottom: 3rem;
	}

	.stat-card {
		background: white;
		border-radius: 16px;
		padding: 2rem;
		text-align: center;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
	}

	.stat-value {
		font-size: 2.5rem;
		font-weight: 800;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
		margin-bottom: 0.5rem;
	}

	.stat-label {
		color: #718096;
		font-weight: 500;
	}

	/* Sections */
	.section {
		margin-bottom: 3rem;
	}

	.section h2 {
		font-size: 1.875rem;
		font-weight: 700;
		color: white;
		margin-bottom: 1.5rem;
		text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
	}

	/* Next Steps */
	.next-steps {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
		gap: 1.5rem;
	}

	.next-step-card {
		background: white;
		border-radius: 16px;
		padding: 1.75rem;
		text-decoration: none;
		transition: all 0.3s;
		box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}

	.next-step-card:hover {
		transform: translateY(-4px);
		box-shadow: 0 8px 25px rgba(102, 126, 234, 0.2);
	}

	.badge {
		display: inline-block;
		padding: 0.25rem 0.75rem;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		border-radius: 20px;
		font-size: 0.75rem;
		font-weight: 600;
		width: fit-content;
	}

	.next-step-card h3 {
		font-size: 1.25rem;
		font-weight: 700;
		color: #2d3748;
		flex: 1;
	}

	.meta {
		display: flex;
		justify-content: space-between;
		align-items: center;
		color: #718096;
		font-size: 0.875rem;
	}

	.arrow {
		font-size: 1.25rem;
		color: #667eea;
	}

	/* Tiers */
	.tier {
		background: white;
		border-radius: 20px;
		padding: 2rem;
		margin-bottom: 2rem;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
	}

	.tier-header {
		margin-bottom: 1.5rem;
	}

	.tier-info h3 {
		font-size: 1.5rem;
		font-weight: 700;
		margin-bottom: 0.25rem;
	}

	.tier-info p {
		color: #718096;
	}

	.progress-bar {
		height: 8px;
		background: #e5e7eb;
		border-radius: 10px;
		overflow: hidden;
		margin-top: 0.75rem;
	}

	.progress-fill {
		height: 100%;
		border-radius: 10px;
		transition: width 0.3s;
	}

	/* Modules */
	.modules {
		display: grid;
		gap: 1rem;
	}

	.module-card {
		display: flex;
		gap: 1rem;
		padding: 1.25rem;
		border: 2px solid #e5e7eb;
		border-radius: 12px;
		text-decoration: none;
		transition: all 0.2s;
		cursor: pointer;
	}

	.module-card:not(.locked):hover {
		border-color: #667eea;
		background: #f7fafc;
		transform: translateX(4px);
	}

	.module-card.completed {
		background: #f0fdf4;
		border-color: #86efac;
	}

	.module-card.locked {
		opacity: 0.6;
		cursor: not-allowed;
	}

	.module-icon {
		width: 48px;
		height: 48px;
		display: flex;
		align-items: center;
		justify-content: center;
		background: #f7fafc;
		border-radius: 12px;
		font-size: 1.5rem;
		flex-shrink: 0;
	}

	.module-card.completed .module-icon {
		background: #d1fae5;
	}

	.module-content {
		flex: 1;
	}

	.module-content h4 {
		font-size: 1.125rem;
		font-weight: 600;
		color: #2d3748;
		margin-bottom: 0.5rem;
	}

	.module-meta {
		display: flex;
		gap: 1rem;
		font-size: 0.875rem;
		color: #718096;
	}

	.status {
		padding: 0.125rem 0.75rem;
		border-radius: 12px;
		font-weight: 600;
		font-size: 0.75rem;
	}

	.status.completed {
		background: #d1fae5;
		color: #065f46;
	}

	.status.locked {
		background: #fee2e2;
		color: #991b1b;
	}

	.status.available {
		background: #dbeafe;
		color: #1e40af;
	}

	@media (max-width: 768px) {
		.welcome {
			flex-direction: column;
			text-align: center;
			gap: 1.5rem;
		}

		.welcome h1 {
			font-size: 1.75rem;
		}

		.stats-grid {
			grid-template-columns: 1fr;
		}

		.next-steps {
			grid-template-columns: 1fr;
		}
	}
</style>