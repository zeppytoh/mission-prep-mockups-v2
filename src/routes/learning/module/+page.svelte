<script lang="ts">
	import { onMount } from 'svelte';
	
	let scrollProgress = $state(0);
	let isCompleted = $state(false);

	const module = {
		title: 'First Week Survival Guide',
		tier: 'Pre-Arrival Essentials',
		time: 10,
		description: 'Essential information for your first week in Japan, from arriving at the airport to settling into your accommodation.'
	};

	onMount(() => {
		const updateProgress = () => {
			const windowHeight = window.innerHeight;
			const documentHeight = document.documentElement.scrollHeight;
			const scrollTop = window.scrollY;
			const maxScroll = documentHeight - windowHeight;
			scrollProgress = (scrollTop / maxScroll) * 100;
		};

		window.addEventListener('scroll', updateProgress);
		return () => window.removeEventListener('scroll', updateProgress);
	});
</script>

<div class="page">
	<!-- Progress Bar -->
	<div class="progress-bar-fixed">
		<div class="progress-fill" style="width: {scrollProgress}%"></div>
	</div>

	<!-- Module Header -->
	<div class="module-header">
		<div class="container">
			<a href="/learning" class="back-link">← Back to Dashboard</a>
			<div class="header-content">
				<div class="badge">{module.tier}</div>
				<h1>{module.title}</h1>
				<p class="description">{module.description}</p>
				<div class="meta">
					<span>⏱ {module.time} minutes</span>
					<span>📖 7 sections</span>
				</div>
			</div>
		</div>
	</div>

	<!-- Module Content -->
	<div class="content">
		<div class="container">
			<section class="content-section">
				<h2>🛬 Arriving at Narita/Haneda Airport</h2>
				<p>When you land at Tokyo's international airports, you'll go through several steps. Here's what to expect and how to navigate each one smoothly.</p>
				
				<div class="info-box">
					<h4>Immigration Process</h4>
					<ul>
						<li>Have your passport and landing card ready (filled out on plane)</li>
						<li>Present your visa or visa waiver documentation</li>
						<li>Fingerprints and photo will be taken</li>
						<li>Answer questions about your stay purpose and duration</li>
					</ul>
				</div>

				<p>After clearing immigration, collect your luggage from the carousel. Then proceed to customs. Most travelers will go through the "Nothing to Declare" green lane.</p>
			</section>

			<section class="content-section">
				<h2>🚄 Getting to Your Accommodation</h2>
				<p>Tokyo has excellent public transportation. Here are your main options from the airport:</p>

				<div class="comparison-grid">
					<div class="comparison-card">
						<h4>Narita Express (N'EX)</h4>
						<p><strong>Time:</strong> 60 min to Tokyo Station</p>
						<p><strong>Cost:</strong> ¥3,070</p>
						<p><strong>Best for:</strong> Central Tokyo destinations</p>
					</div>
					<div class="comparison-card">
						<h4>Keisei Skyliner</h4>
						<p><strong>Time:</strong> 41 min to Ueno</p>
						<p><strong>Cost:</strong> ¥2,520</p>
						<p><strong>Best for:</strong> Northern Tokyo areas</p>
					</div>
					<div class="comparison-card">
						<h4>Airport Limousine Bus</h4>
						<p><strong>Time:</strong> 75-90 min</p>
						<p><strong>Cost:</strong> ¥3,200</p>
						<p><strong>Best for:</strong> Hotels and specific areas</p>
					</div>
				</div>

				<div class="tip-box">
					<strong>💡 Pro Tip:</strong> Purchase a Suica or Pasmo IC card at the airport for easy transit payments throughout Japan.
				</div>
			</section>

			<section class="content-section">
				<h2>🏠 First Night Essentials</h2>
				<p>Once you arrive at your accommodation, here's what to do first:</p>

				<div class="checklist">
					<label>
						<input type="checkbox" />
						<span>Check-in and understand house rules</span>
					</label>
					<label>
						<input type="checkbox" />
						<span>Locate emergency exits and procedures</span>
					</label>
					<label>
						<input type="checkbox" />
						<span>Find nearest convenience store (konbini)</span>
					</label>
					<label>
						<input type="checkbox" />
						<span>Set up any provided Wi-Fi</span>
					</label>
					<label>
						<input type="checkbox" />
						<span>Message your team leader that you've arrived safely</span>
					</label>
				</div>
			</section>

			<section class="content-section">
				<h2>🏪 Convenience Stores Are Your Friend</h2>
				<p>Japanese convenience stores (konbini) like 7-Eleven, FamilyMart, and Lawson are incredibly useful. You can:</p>
				<ul>
					<li>Buy ready-to-eat meals, snacks, and drinks</li>
					<li>Use ATMs (they accept international cards)</li>
					<li>Pay bills and top up IC cards</li>
					<li>Use clean restrooms (free!)</li>
					<li>Print documents and buy tickets</li>
				</ul>
			</section>

			<section class="content-section">
				<h2>🗣️ Survival Japanese Phrases</h2>
				<p>These basic phrases will help you through your first days:</p>

				<div class="phrase-list">
					<div class="phrase">
						<div class="japanese">すみません (Sumimasen)</div>
						<div class="meaning">Excuse me / Sorry / Thank you</div>
					</div>
					<div class="phrase">
						<div class="japanese">ありがとうございます (Arigatou gozaimasu)</div>
						<div class="meaning">Thank you very much</div>
					</div>
					<div class="phrase">
						<div class="japanese">英語を話せますか？(Eigo wo hanasemasu ka?)</div>
						<div class="meaning">Do you speak English?</div>
					</div>
					<div class="phrase">
						<div class="japanese">お願いします (Onegaishimasu)</div>
						<div class="meaning">Please / I request this</div>
					</div>
					<div class="phrase">
						<div class="japanese">わかりません (Wakarimasen)</div>
						<div class="meaning">I don't understand</div>
					</div>
				</div>
			</section>

			<!-- Reflection -->
			<section class="reflection-section">
				<h2>💭 Reflection Questions</h2>
				<p>Take a moment to think about and write down your responses:</p>

				<div class="reflection-input">
					<label for="q1">What are you most excited about for your first week in Japan?</label>
					<textarea id="q1" rows="4" placeholder="Type your reflection here..."></textarea>
				</div>

				<div class="reflection-input">
					<label for="q2">What concerns do you have about navigating Tokyo? How can you prepare for them?</label>
					<textarea id="q2" rows="4" placeholder="Type your reflection here..."></textarea>
				</div>
			</section>

			<!-- Complete Module -->
			<div class="complete-section">
				<button 
					class="complete-button" 
					class:completed={isCompleted}
					onclick={() => isCompleted = !isCompleted}
				>
					{isCompleted ? '✓ Completed' : 'Mark as Complete'}
				</button>
				<p class="next-module">
					Next: <a href="/learning/module">Ministry Context Overview</a>
				</p>
			</div>
		</div>
	</div>
</div>

<style>
	.page {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		min-height: 100vh;
	}

	.container {
		max-width: 800px;
		margin: 0 auto;
		padding: 0 2rem;
	}

	/* Progress Bar */
	.progress-bar-fixed {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		height: 4px;
		background: rgba(255, 255, 255, 0.2);
		z-index: 1000;
	}

	.progress-fill {
		height: 100%;
		background: linear-gradient(90deg, #48bb78, #38a169);
		transition: width 0.1s;
	}

	/* Module Header */
	.module-header {
		background: white;
		padding: 3rem 0;
		margin-bottom: 2rem;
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

	.badge {
		display: inline-block;
		padding: 0.375rem 1rem;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		border-radius: 20px;
		font-size: 0.875rem;
		font-weight: 600;
		margin-bottom: 1rem;
	}

	.module-header h1 {
		font-size: 2.5rem;
		font-weight: 800;
		color: #2d3748;
		margin-bottom: 1rem;
		line-height: 1.2;
	}

	.description {
		font-size: 1.125rem;
		color: #4a5568;
		line-height: 1.6;
		margin-bottom: 1.5rem;
	}

	.meta {
		display: flex;
		gap: 2rem;
		color: #718096;
		font-weight: 500;
	}

	/* Content */
	.content {
		padding-bottom: 4rem;
	}

	.content-section {
		background: white;
		border-radius: 20px;
		padding: 2.5rem;
		margin-bottom: 2rem;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
	}

	.content-section h2 {
		font-size: 1.75rem;
		font-weight: 700;
		color: #2d3748;
		margin-bottom: 1.5rem;
		line-height: 1.3;
	}

	.content-section p {
		color: #4a5568;
		line-height: 1.8;
		margin-bottom: 1.5rem;
		font-size: 1.0625rem;
	}

	.content-section ul {
		margin-left: 1.5rem;
		color: #4a5568;
		line-height: 1.8;
	}

	.content-section li {
		margin-bottom: 0.5rem;
	}

	/* Info Box */
	.info-box {
		background: #f0f9ff;
		border-left: 4px solid #3b82f6;
		padding: 1.5rem;
		border-radius: 8px;
		margin: 1.5rem 0;
	}

	.info-box h4 {
		color: #1e40af;
		margin-bottom: 1rem;
		font-size: 1.125rem;
		font-weight: 700;
	}

	.info-box ul {
		margin-left: 1.5rem;
		color: #1e3a8a;
	}

	/* Tip Box */
	.tip-box {
		background: #fef3c7;
		border-left: 4px solid #f59e0b;
		padding: 1rem 1.5rem;
		border-radius: 8px;
		margin: 1.5rem 0;
		color: #92400e;
	}

	/* Comparison Grid */
	.comparison-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
		gap: 1.5rem;
		margin: 1.5rem 0;
	}

	.comparison-card {
		background: #f7fafc;
		padding: 1.5rem;
		border-radius: 12px;
		border: 2px solid #e5e7eb;
	}

	.comparison-card h4 {
		color: #2d3748;
		font-weight: 700;
		margin-bottom: 1rem;
		font-size: 1.125rem;
	}

	.comparison-card p {
		color: #4a5568;
		margin-bottom: 0.5rem;
		font-size: 0.9375rem;
	}

	/* Checklist */
	.checklist {
		display: flex;
		flex-direction: column;
		gap: 1rem;
		margin: 1.5rem 0;
	}

	.checklist label {
		display: flex;
		align-items: center;
		gap: 1rem;
		padding: 1rem;
		background: #f7fafc;
		border-radius: 8px;
		cursor: pointer;
		transition: background 0.2s;
	}

	.checklist label:hover {
		background: #edf2f7;
	}

	.checklist input[type="checkbox"] {
		width: 20px;
		height: 20px;
		cursor: pointer;
	}

	.checklist span {
		color: #2d3748;
		font-weight: 500;
	}

	/* Phrase List */
	.phrase-list {
		display: flex;
		flex-direction: column;
		gap: 1rem;
		margin: 1.5rem 0;
	}

	.phrase {
		background: #f7fafc;
		padding: 1.25rem;
		border-radius: 12px;
		border-left: 4px solid #667eea;
	}

	.japanese {
		font-size: 1.25rem;
		font-weight: 700;
		color: #2d3748;
		margin-bottom: 0.5rem;
	}

	.meaning {
		color: #4a5568;
		font-style: italic;
	}

	/* Reflection Section */
	.reflection-section {
		background: #faf5ff;
		border-radius: 20px;
		padding: 2.5rem;
		margin-bottom: 2rem;
		border: 2px solid #e9d5ff;
	}

	.reflection-section h2 {
		color: #6b21a8;
		margin-bottom: 1rem;
	}

	.reflection-section > p {
		color: #7c3aed;
		margin-bottom: 2rem;
	}

	.reflection-input {
		margin-bottom: 1.5rem;
	}

	.reflection-input label {
		display: block;
		font-weight: 600;
		color: #5b21b6;
		margin-bottom: 0.75rem;
	}

	.reflection-input textarea {
		width: 100%;
		padding: 1rem;
		border: 2px solid #e9d5ff;
		border-radius: 12px;
		font-family: inherit;
		font-size: 1rem;
		resize: vertical;
		transition: border-color 0.2s;
	}

	.reflection-input textarea:focus {
		outline: none;
		border-color: #a78bfa;
	}

	/* Complete Section */
	.complete-section {
		background: white;
		border-radius: 20px;
		padding: 2.5rem;
		text-align: center;
	}

	.complete-button {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		border: none;
		padding: 1.25rem 3rem;
		border-radius: 50px;
		font-size: 1.125rem;
		font-weight: 700;
		cursor: pointer;
		transition: all 0.3s;
		box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
	}

	.complete-button:hover {
		transform: translateY(-2px);
		box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
	}

	.complete-button.completed {
		background: linear-gradient(135deg, #48bb78 0%, #38a169 100%);
	}

	.next-module {
		margin-top: 1.5rem;
		color: #718096;
	}

	.next-module a {
		color: #667eea;
		font-weight: 600;
		text-decoration: none;
	}

	.next-module a:hover {
		text-decoration: underline;
	}

	@media (max-width: 768px) {
		.module-header h1 {
			font-size: 1.875rem;
		}

		.comparison-grid {
			grid-template-columns: 1fr;
		}

		.content-section {
			padding: 1.5rem;
		}
	}
</style>