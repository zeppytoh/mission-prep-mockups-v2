<script lang="ts">
	let copied = $state(false);

	const tool = {
		title: 'First Meeting Script',
		category: 'Communication Tools',
		type: 'script',
		icon: '💬',
		color: '#0891b2',
		time: 3,
		usageCount: 47,
		lastUpdated: '3 days ago',
		tags: ['conversation', 'first-meeting', 'script', 'evangelism']
	};

	const relatedTools = [
		{ title: 'Basic Japanese Phrases', icon: '🗣️', time: 15 },
		{ title: 'Post-Meeting Survey', icon: '📋', time: 2 },
		{ title: 'Follow-up Message Templates', icon: '📱', time: 5 }
	];

	function copyScript() {
		const scriptText = document.querySelector('.script-content')?.textContent;
		if (scriptText) {
			navigator.clipboard.writeText(scriptText);
			copied = true;
			setTimeout(() => copied = false, 2000);
		}
	}
</script>

<div class="page">
	<div class="container">
		<!-- Tool Header -->
		<div class="tool-header">
			<a href="/toolbox" class="back-link">← Back to Tools</a>
			
			<div class="header-content">
				<div class="icon-badge" style="background: {tool.color}20; color: {tool.color}">
					<span class="icon">{tool.icon}</span>
				</div>
				<div class="header-text">
					<div class="category">{tool.category}</div>
					<h1>{tool.title}</h1>
					<div class="meta">
						<span>⏱ {tool.time} min read</span>
						<span>•</span>
						<span>✓ Used {tool.usageCount} times</span>
						<span>•</span>
						<span>Updated {tool.lastUpdated}</span>
					</div>
				</div>
			</div>

			<div class="actions">
				<button class="action-btn" onclick={copyScript}>
					{copied ? '✓ Copied!' : '📋 Copy'}
				</button>
				<button class="action-btn">
					💾 Save
				</button>
				<button class="action-btn">
					📤 Share
				</button>
			</div>
		</div>

		<!-- Main Content -->
		<div class="content-area">
			<div class="main-content">
				<!-- Introduction -->
				<div class="content-section">
					<h2>When to Use This Script</h2>
					<div class="highlight-box">
						<p>Use this script when meeting someone for the first time in a café, restaurant, or social setting. It's designed to build trust naturally while opening doors for spiritual conversations.</p>
					</div>
				</div>

				<!-- Script Content -->
				<div class="content-section script-section">
					<h2>The Script</h2>
					
					<div class="script-block">
						<h3>1. Opening & Small Talk (2-3 minutes)</h3>
						<div class="script-content">
							<p><strong>Start with appreciation:</strong></p>
							<p>"Thank you so much for taking time to meet with me today! I know you're busy."</p>
							<p class="note">→ <em>Wait for their response, acknowledge it warmly</em></p>

							<p><strong>Light conversation starter:</strong></p>
							<p>"Have you been to this café before? / How was your day today?"</p>
							<p class="note">→ <em>Listen actively, show genuine interest</em></p>
						</div>
					</div>

					<div class="script-block">
						<h3>2. Your Story (3-5 minutes)</h3>
						<div class="script-content">
							<p><strong>Natural transition:</strong></p>
							<p>"I'm really interested in learning about Japanese culture and meeting people here. Can I tell you a bit about why I'm in Japan?"</p>
							
							<p><strong>Share briefly:</strong></p>
							<p>"I'm part of a group that helps people explore life's big questions – like purpose, meaning, and relationships. We've found that many people in Tokyo are curious about these topics but don't always have someone to discuss them with."</p>
							
							<p class="note">→ <em>Pause to gauge their reaction</em></p>
						</div>
					</div>

					<div class="script-block">
						<h3>3. Learn About Them (5-8 minutes)</h3>
						<div class="script-content">
							<p><strong>Open-ended questions:</strong></p>
							<ul>
								<li>"What do you do? What do you enjoy about your work?"</li>
								<li>"What are you passionate about?"</li>
								<li>"Do you have any hobbies or interests outside of work?"</li>
							</ul>

							<p><strong>Deeper questions (if conversation flows well):</strong></p>
							<ul>
								<li>"What matters most to you in life?"</li>
								<li>"Have you ever thought about spiritual things?"</li>
								<li>"Do you have a faith background?"</li>
							</ul>

							<p class="tip">💡 <strong>Tip:</strong> Listen 80%, talk 20%. Your goal is to understand them, not persuade them.</p>
						</div>
					</div>

					<div class="script-block">
						<h3>4. Bridge to Follow-up (2-3 minutes)</h3>
						<div class="script-content">
							<p><strong>If conversation was good:</strong></p>
							<p>"I've really enjoyed talking with you! Would you be interested in meeting again? Maybe we could grab coffee next week and talk more?"</p>

							<p><strong>If they seem hesitant:</strong></p>
							<p>"No pressure at all! If you're ever curious to chat more, here's my LINE ID. Feel free to message anytime."</p>

							<p><strong>Before ending:</strong></p>
							<p>"Would it be okay if I pray for you this week? Is there anything specific going on in your life I could pray about?"</p>
							<p class="note">→ <em>Respect their answer either way</em></p>
						</div>
					</div>

					<div class="script-block">
						<h3>5. Gracious Closing</h3>
						<div class="script-content">
							<p>"Thank you again for meeting with me today! I hope you have a wonderful rest of your day."</p>
							<p class="note">→ <em>Exchange contact info if they're open to it</em></p>
						</div>
					</div>
				</div>

				<!-- Important Reminders -->
				<div class="content-section">
					<h2>⚠️ Important Cultural Notes</h2>
					<div class="warning-box">
						<ul>
							<li><strong>Be humble:</strong> Japanese culture values humility. Don't be overly assertive or pushy.</li>
							<li><strong>Read the atmosphere (空気を読む):</strong> Pay attention to non-verbal cues. If they seem uncomfortable, back off.</li>
							<li><strong>Respect silence:</strong> Pauses in conversation are normal and comfortable in Japan.</li>
							<li><strong>Avoid direct questions about age, income, or religion</strong> unless they bring it up first.</li>
							<li><strong>Always end positively:</strong> Even if the conversation doesn't go as hoped, leave them with a good impression.</li>
						</ul>
					</div>
				</div>

				<!-- After the Meeting -->
				<div class="content-section">
					<h2>📝 After the Meeting</h2>
					<div class="action-checklist">
						<label>
							<input type="checkbox" />
							<span>Complete the Post-Meeting Survey to record details</span>
						</label>
						<label>
							<input type="checkbox" />
							<span>Send a thank-you message within 24 hours</span>
						</label>
						<label>
							<input type="checkbox" />
							<span>Pray for the person by name</span>
						</label>
						<label>
							<input type="checkbox" />
							<span>Update your team on how it went</span>
						</label>
						<label>
							<input type="checkbox" />
							<span>Plan your follow-up approach</span>
						</label>
					</div>
				</div>

				<!-- Tags -->
				<div class="tags-section">
					<h3>Tags</h3>
					<div class="tags">
						{#each tool.tags as tag}
							<span class="tag">{tag}</span>
						{/each}
					</div>
				</div>
			</div>

			<!-- Sidebar -->
			<aside class="sidebar">
				<!-- Quick Actions -->
				<div class="sidebar-card">
					<h3>Quick Actions</h3>
					<button class="sidebar-action">
						<span class="action-icon">📱</span>
						<span>Use with Contact</span>
					</button>
					<button class="sidebar-action">
						<span class="action-icon">🖨️</span>
						<span>Print</span>
					</button>
					<button class="sidebar-action">
						<span class="action-icon">📥</span>
						<span>Download PDF</span>
					</button>
				</div>

				<!-- Related Tools -->
				<div class="sidebar-card">
					<h3>Related Tools</h3>
					<div class="related-tools">
						{#each relatedTools as related}
							<a href="/toolbox/tool" class="related-tool">
								<span class="related-icon">{related.icon}</span>
								<div>
									<div class="related-title">{related.title}</div>
									<div class="related-time">⏱ {related.time} min</div>
								</div>
							</a>
						{/each}
					</div>
				</div>

				<!-- Feedback -->
				<div class="sidebar-card">
					<h3>Was this helpful?</h3>
					<div class="feedback-buttons">
						<button class="feedback-btn">👍 Yes</button>
						<button class="feedback-btn">👎 No</button>
					</div>
					<p class="feedback-text">Your feedback helps us improve</p>
				</div>
			</aside>
		</div>
	</div>
</div>

<style>
	.page {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		min-height: 100vh;
		padding-bottom: 3rem;
	}

	.container {
		max-width: 1400px;
		margin: 0 auto;
		padding: 2rem;
	}

	/* Tool Header */
	.tool-header {
		background: white;
		border-radius: 24px;
		padding: 2.5rem;
		margin-bottom: 2rem;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
	}

	.back-link {
		display: inline-flex;
		align-items: center;
		color: #667eea;
		text-decoration: none;
		font-weight: 600;
		margin-bottom: 2rem;
		transition: color 0.2s;
	}

	.back-link:hover {
		color: #764ba2;
	}

	.header-content {
		display: flex;
		gap: 2rem;
		align-items: start;
		margin-bottom: 2rem;
	}

	.icon-badge {
		width: 80px;
		height: 80px;
		border-radius: 20px;
		display: flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
	}

	.icon {
		font-size: 2.5rem;
	}

	.header-text {
		flex: 1;
	}

	.category {
		color: #718096;
		font-size: 0.9375rem;
		font-weight: 600;
		margin-bottom: 0.5rem;
	}

	.tool-header h1 {
		font-size: 2.5rem;
		font-weight: 800;
		color: #2d3748;
		margin-bottom: 1rem;
		line-height: 1.2;
	}

	.meta {
		display: flex;
		gap: 0.75rem;
		flex-wrap: wrap;
		color: #718096;
		font-size: 0.9375rem;
	}

	.actions {
		display: flex;
		gap: 1rem;
		flex-wrap: wrap;
	}

	.action-btn {
		padding: 0.75rem 1.5rem;
		border: 2px solid #e5e7eb;
		background: white;
		border-radius: 12px;
		font-weight: 600;
		cursor: pointer;
		transition: all 0.2s;
	}

	.action-btn:hover {
		border-color: #667eea;
		background: #f7fafc;
	}

	/* Content Area */
	.content-area {
		display: grid;
		grid-template-columns: 1fr 350px;
		gap: 2rem;
		align-items: start;
	}

	.main-content {
		background: white;
		border-radius: 24px;
		padding: 3rem;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
	}

	.content-section {
		margin-bottom: 3rem;
	}

	.content-section:last-child {
		margin-bottom: 0;
	}

	.content-section h2 {
		font-size: 1.875rem;
		font-weight: 700;
		color: #2d3748;
		margin-bottom: 1.5rem;
	}

	.content-section h3 {
		font-size: 1.25rem;
		font-weight: 700;
		color: #2d3748;
		margin-bottom: 1rem;
	}

	/* Highlight Box */
	.highlight-box {
		background: linear-gradient(135deg, #667eea15, #764ba215);
		border-left: 4px solid #667eea;
		padding: 1.5rem;
		border-radius: 12px;
	}

	.highlight-box p {
		color: #2d3748;
		line-height: 1.7;
		font-size: 1.0625rem;
	}

	/* Script Blocks */
	.script-block {
		background: #f7fafc;
		border-radius: 16px;
		padding: 2rem;
		margin-bottom: 1.5rem;
	}

	.script-block:last-child {
		margin-bottom: 0;
	}

	.script-block h3 {
		color: #0891b2;
		margin-bottom: 1.5rem;
	}

	.script-content p {
		color: #2d3748;
		line-height: 1.8;
		margin-bottom: 1rem;
		font-size: 1.0625rem;
	}

	.script-content p strong {
		color: #1a202c;
		display: block;
		margin-bottom: 0.5rem;
	}

	.script-content ul {
		margin-left: 1.5rem;
		margin-bottom: 1rem;
	}

	.script-content li {
		color: #2d3748;
		margin-bottom: 0.75rem;
		line-height: 1.8;
	}

	.note {
		color: #718096 !important;
		font-style: italic;
		font-size: 0.9375rem !important;
		padding-left: 1.5rem;
	}

	.tip {
		background: #fef3c7;
		padding: 1rem 1.25rem;
		border-radius: 8px;
		border-left: 4px solid #f59e0b;
		margin-top: 1rem;
	}

	.tip strong {
		color: #92400e;
	}

	/* Warning Box */
	.warning-box {
		background: #fef2f2;
		border-left: 4px solid #dc2626;
		padding: 1.5rem;
		border-radius: 12px;
	}

	.warning-box ul {
		margin-left: 1.5rem;
	}

	.warning-box li {
		color: #991b1b;
		margin-bottom: 0.75rem;
		line-height: 1.7;
	}

	/* Action Checklist */
	.action-checklist {
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}

	.action-checklist label {
		display: flex;
		align-items: center;
		gap: 1rem;
		padding: 1rem;
		background: #f7fafc;
		border-radius: 12px;
		cursor: pointer;
		transition: background 0.2s;
	}

	.action-checklist label:hover {
		background: #edf2f7;
	}

	.action-checklist input[type="checkbox"] {
		width: 20px;
		height: 20px;
		cursor: pointer;
	}

	.action-checklist span {
		color: #2d3748;
		font-weight: 500;
		flex: 1;
	}

	/* Tags */
	.tags-section h3 {
		font-size: 1rem;
		font-weight: 700;
		color: #718096;
		margin-bottom: 1rem;
	}

	.tags {
		display: flex;
		gap: 0.75rem;
		flex-wrap: wrap;
	}

	.tag {
		background: #edf2f7;
		color: #4a5568;
		padding: 0.5rem 1rem;
		border-radius: 20px;
		font-size: 0.875rem;
		font-weight: 600;
	}

	/* Sidebar */
	.sidebar {
		position: sticky;
		top: 2rem;
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
	}

	.sidebar-card {
		background: white;
		border-radius: 20px;
		padding: 1.5rem;
		box-shadow: 0 2px 15px rgba(0, 0, 0, 0.08);
	}

	.sidebar-card h3 {
		font-size: 1.125rem;
		font-weight: 700;
		color: #2d3748;
		margin-bottom: 1rem;
	}

	.sidebar-action {
		width: 100%;
		display: flex;
		align-items: center;
		gap: 0.75rem;
		padding: 0.875rem;
		background: #f7fafc;
		border: 2px solid #e5e7eb;
		border-radius: 12px;
		font-weight: 600;
		color: #2d3748;
		cursor: pointer;
		transition: all 0.2s;
		margin-bottom: 0.75rem;
	}

	.sidebar-action:hover {
		background: white;
		border-color: #667eea;
		color: #667eea;
	}

	.action-icon {
		font-size: 1.25rem;
	}

	/* Related Tools */
	.related-tools {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	.related-tool {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		padding: 0.875rem;
		background: #f7fafc;
		border-radius: 12px;
		text-decoration: none;
		transition: background 0.2s;
	}

	.related-tool:hover {
		background: #edf2f7;
	}

	.related-icon {
		font-size: 1.5rem;
	}

	.related-title {
		font-weight: 600;
		color: #2d3748;
		font-size: 0.9375rem;
	}

	.related-time {
		font-size: 0.8125rem;
		color: #718096;
	}

	/* Feedback */
	.feedback-buttons {
		display: flex;
		gap: 0.75rem;
		margin-bottom: 0.75rem;
	}

	.feedback-btn {
		flex: 1;
		padding: 0.75rem;
		border: 2px solid #e5e7eb;
		background: #f7fafc;
		border-radius: 12px;
		font-size: 1.25rem;
		cursor: pointer;
		transition: all 0.2s;
	}

	.feedback-btn:hover {
		border-color: #667eea;
		background: white;
	}

	.feedback-text {
		font-size: 0.8125rem;
		color: #718096;
		text-align: center;
	}

	@media (max-width: 1024px) {
		.content-area {
			grid-template-columns: 1fr;
		}

		.sidebar {
			position: static;
		}

		.tool-header h1 {
			font-size: 2rem;
		}

		.header-content {
			flex-direction: column;
		}
	}

	@media (max-width: 768px) {
		.container {
			padding: 1rem;
		}

		.tool-header {
			padding: 1.5rem;
		}

		.main-content {
			padding: 1.5rem;
		}

		.tool-header h1 {
			font-size: 1.5rem;
		}
	}
</style>