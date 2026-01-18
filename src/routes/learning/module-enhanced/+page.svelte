<script lang="ts">
	import { onMount } from 'svelte';
	
	let scrollProgress = $state(0);
	let showQuiz = $state(false);
	let quizAnswers = $state<Record<string, string>>({});
	let quizSubmitted = $state(false);
	let quizScore = $state(0);
	let reflectionText1 = $state('');
	let reflectionText2 = $state('');
	let lastSaved = $state<Date | null>(null);
	let isCompleted = $state(false);

	const module = {
		title: 'First Week Survival Guide',
		tier: 'Pre-Arrival Essentials',
		time: 10,
		description: 'Essential information for your first week in Japan, from arriving at the airport to settling into your accommodation.',
		passingScore: 70
	};

	const quiz = {
		questions: [
			{
				id: 'q1',
				question: 'Which train is the fastest from Narita Airport to central Tokyo?',
				options: [
					{ id: 'a', text: 'Narita Express (N\'EX)' },
					{ id: 'b', text: 'Keisei Skyliner' },
					{ id: 'c', text: 'Airport Limousine Bus' },
					{ id: 'd', text: 'Local train' }
				],
				correct: 'b',
				explanation: 'The Keisei Skyliner takes only 41 minutes to Ueno, making it the fastest option.'
			},
			{
				id: 'q2',
				question: 'What should you say when you want to get someone\'s attention politely?',
				options: [
					{ id: 'a', text: 'Hey!' },
					{ id: 'b', text: 'Sumimasen' },
					{ id: 'c', text: 'Konnichiwa' },
					{ id: 'd', text: 'Ohayo' }
				],
				correct: 'b',
				explanation: 'Sumimasen (すみません) is the polite way to get attention, and also means "excuse me" or "sorry".'
			},
			{
				id: 'q3',
				question: 'What is the most important thing to do when you first arrive at your accommodation?',
				options: [
					{ id: 'a', text: 'Take a nap' },
					{ id: 'b', text: 'Go explore the neighborhood' },
					{ id: 'c', text: 'Message your team leader that you arrived safely' },
					{ id: 'd', text: 'Unpack everything' }
				],
				correct: 'c',
				explanation: 'Your team leader needs to know you\'ve arrived safely. This should be your first priority.'
			},
			{
				id: 'q4',
				question: 'Which IC card can you use for public transportation throughout Japan?',
				options: [
					{ id: 'a', text: 'Credit card' },
					{ id: 'b', text: 'Suica or Pasmo' },
					{ id: 'c', text: 'Driver\'s license' },
					{ id: 'd', text: 'Passport' }
				],
				correct: 'b',
				explanation: 'Suica and Pasmo are rechargeable IC cards that work on trains, buses, and even in convenience stores.'
			}
		]
	};

	function submitQuiz() {
		let correct = 0;
		quiz.questions.forEach(q => {
			if (quizAnswers[q.id] === q.correct) correct++;
		});
		quizScore = Math.round((correct / quiz.questions.length) * 100);
		quizSubmitted = true;
	}

	function retakeQuiz() {
		quizAnswers = {};
		quizSubmitted = false;
		quizScore = 0;
	}

	// Auto-save reflections
	let saveTimeout: ReturnType<typeof setTimeout>;
	function autoSaveReflections() {
		clearTimeout(saveTimeout);
		saveTimeout = setTimeout(() => {
			lastSaved = new Date();
			// In real app: save to backend
			console.log('Reflections saved:', { reflectionText1, reflectionText2 });
		}, 1000);
	}

	$effect(() => {
		// Watch for changes to reflection text
		if (reflectionText1 || reflectionText2) {
			autoSaveReflections();
		}
	});

	onMount(() => {
		const updateProgress = () => {
			const windowHeight = window.innerHeight;
			const documentHeight = document.documentElement.scrollHeight;
			const scrollTop = window.scrollY;
			const maxScroll = documentHeight - windowHeight;
			scrollProgress = Math.min((scrollTop / maxScroll) * 100, 100);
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
					<span>✅ Quiz included</span>
					<span>💭 2 reflections</span>
				</div>
			</div>
		</div>
	</div>

	<!-- Module Content -->
	<div class="content">
		<div class="container">
			<!-- Learning Content Sections (Abbreviated) -->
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
			</section>

			<section class="content-section">
				<h2>🚄 Getting to Your Accommodation</h2>
				<p>Tokyo has excellent public transportation. Here are your main options from the airport:</p>

				<div class="comparison-grid">
					<div class="comparison-card">
						<h4>Narita Express (N'EX)</h4>
						<p><strong>Time:</strong> 60 min to Tokyo Station</p>
						<p><strong>Cost:</strong> ¥3,070</p>
					</div>
					<div class="comparison-card highlight">
						<h4>Keisei Skyliner</h4>
						<p><strong>Time:</strong> 41 min to Ueno</p>
						<p><strong>Cost:</strong> ¥2,520</p>
						<div class="fastest-badge">⚡ Fastest</div>
					</div>
					<div class="comparison-card">
						<h4>Airport Limousine Bus</h4>
						<p><strong>Time:</strong> 75-90 min</p>
						<p><strong>Cost:</strong> ¥3,200</p>
					</div>
				</div>

				<div class="tip-box">
					<strong>💡 Pro Tip:</strong> Purchase a Suica or Pasmo IC card at the airport for easy transit payments throughout Japan.
				</div>
			</section>

			<section class="content-section">
				<h2>🗣️ Essential Survival Phrases</h2>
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
						<div class="japanese">お願いします (Onegaishimasu)</div>
						<div class="meaning">Please / I request this</div>
					</div>
				</div>
			</section>

			<!-- Quiz Section -->
			<section class="quiz-section">
				<div class="quiz-header">
					<h2>✏️ Comprehension Check</h2>
					<p>Test your understanding of this module. You need {module.passingScore}% to pass.</p>
				</div>

				{#if !showQuiz}
					<button class="start-quiz-btn" onclick={() => showQuiz = true}>
						Start Quiz
					</button>
				{:else}
					<div class="quiz-content">
						{#each quiz.questions as question, i}
							<div class="question-card">
								<div class="question-header">
									<span class="question-number">Question {i + 1}</span>
									{#if quizSubmitted}
										{#if quizAnswers[question.id] === question.correct}
											<span class="result-badge correct">✓ Correct</span>
										{:else}
											<span class="result-badge incorrect">✗ Incorrect</span>
										{/if}
									{/if}
								</div>
								<h3>{question.question}</h3>
								
								<div class="options">
									{#each question.options as option}
										<label 
											class="option" 
											class:selected={quizAnswers[question.id] === option.id}
											class:correct={quizSubmitted && option.id === question.correct}
											class:incorrect={quizSubmitted && quizAnswers[question.id] === option.id && option.id !== question.correct}
										>
											<input 
												type="radio" 
												name={question.id}
												value={option.id}
												bind:group={quizAnswers[question.id]}
												disabled={quizSubmitted}
											/>
											<span class="option-text">{option.text}</span>
											{#if quizSubmitted && option.id === question.correct}
												<span class="check-mark">✓</span>
											{/if}
										</label>
									{/each}
								</div>

								{#if quizSubmitted}
									<div class="explanation">
										<strong>Explanation:</strong> {question.explanation}
									</div>
								{/if}
							</div>
						{/each}

						{#if !quizSubmitted}
							<button 
								class="submit-quiz-btn" 
								onclick={submitQuiz}
								disabled={Object.keys(quizAnswers).length < quiz.questions.length}
							>
								Submit Quiz
							</button>
						{:else}
							<div class="quiz-results">
								<div class="score-display" class:passing={quizScore >= module.passingScore}>
									<div class="score-number">{quizScore}%</div>
									<div class="score-label">
										{#if quizScore >= module.passingScore}
											🎉 Passed! Great work!
										{:else}
											Try again - you've got this!
										{/if}
									</div>
								</div>
								
								{#if quizScore < module.passingScore}
									<button class="retry-btn" onclick={retakeQuiz}>
										Retake Quiz
									</button>
								{/if}
							</div>
						{/if}
					</div>
				{/if}
			</section>

			<!-- Reflection Section -->
			<section class="reflection-section">
				<h2>💭 Reflection Questions</h2>
				<p>Take a moment to process what you've learned. Your responses are saved automatically.</p>
				{#if lastSaved}
					<p class="save-status">✓ Last saved {lastSaved.toLocaleTimeString()}</p>
				{/if}

				<div class="reflection-input">
					<label for="q1">
						<span class="required">*</span>
						What are you most excited about for your first week in Japan?
					</label>
					<textarea 
						id="q1" 
						rows="5" 
						placeholder="Share your thoughts here..."
						bind:value={reflectionText1}
					></textarea>
					<div class="char-count">{reflectionText1.length} characters</div>
				</div>

				<div class="reflection-input">
					<label for="q2">
						<span class="required">*</span>
						What concerns do you have about navigating Tokyo? How will you prepare for them?
					</label>
					<textarea 
						id="q2" 
						rows="5" 
						placeholder="Share your thoughts here..."
						bind:value={reflectionText2}
					></textarea>
					<div class="char-count">{reflectionText2.length} characters</div>
				</div>

				<div class="reflection-note">
					<strong>Note:</strong> Your reflections help you process the material and help us improve the training. 
					Your responses are private unless you choose to share them with your team leader.
				</div>
			</section>

			<!-- Complete Module -->
			<div class="complete-section">
				{#if quizScore >= module.passingScore && reflectionText1.length > 0 && reflectionText2.length > 0}
					<button 
						class="complete-button" 
						class:completed={isCompleted}
						onclick={() => isCompleted = !isCompleted}
					>
						{isCompleted ? '✓ Completed' : 'Mark as Complete'}
					</button>
					<p class="completion-note">
						Great work! You've passed the quiz and completed your reflections.
					</p>
				{:else}
					<div class="requirements">
						<h3>To complete this module:</h3>
						<ul>
							<li class:done={showQuiz && quizScore >= module.passingScore}>
								{showQuiz && quizScore >= module.passingScore ? '✓' : '○'} Pass the quiz ({module.passingScore}% or higher)
							</li>
							<li class:done={reflectionText1.length > 0}>
								{reflectionText1.length > 0 ? '✓' : '○'} Complete reflection question 1
							</li>
							<li class:done={reflectionText2.length > 0}>
								{reflectionText2.length > 0 ? '✓' : '○'} Complete reflection question 2
							</li>
						</ul>
					</div>
				{/if}
				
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
		gap: 1.5rem;
		flex-wrap: wrap;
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
	}

	.content-section p {
		color: #4a5568;
		line-height: 1.8;
		margin-bottom: 1.5rem;
	}

	.content-section ul {
		margin-left: 1.5rem;
		color: #4a5568;
		line-height: 1.8;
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
		font-weight: 700;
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
		grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
		gap: 1rem;
		margin: 1.5rem 0;
	}

	.comparison-card {
		background: #f7fafc;
		padding: 1.25rem;
		border-radius: 12px;
		border: 2px solid #e5e7eb;
		position: relative;
	}

	.comparison-card.highlight {
		border-color: #667eea;
		background: #f0f4ff;
	}

	.comparison-card h4 {
		color: #2d3748;
		font-weight: 700;
		margin-bottom: 0.75rem;
		font-size: 1rem;
	}

	.comparison-card p {
		color: #4a5568;
		margin-bottom: 0.5rem;
		font-size: 0.875rem;
	}

	.fastest-badge {
		background: linear-gradient(135deg, #667eea, #764ba2);
		color: white;
		padding: 0.25rem 0.75rem;
		border-radius: 12px;
		font-size: 0.75rem;
		font-weight: 700;
		margin-top: 0.5rem;
		display: inline-block;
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

	/* Quiz Section */
	.quiz-section {
		background: white;
		border-radius: 20px;
		padding: 2.5rem;
		margin-bottom: 2rem;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
		border: 3px solid #3b82f6;
	}

	.quiz-header {
		margin-bottom: 2rem;
	}

	.quiz-header h2 {
		color: #1e40af;
		margin-bottom: 0.5rem;
	}

	.quiz-header p {
		color: #4a5568;
	}

	.start-quiz-btn {
		width: 100%;
		padding: 1.5rem;
		background: linear-gradient(135deg, #3b82f6, #2563eb);
		color: white;
		border: none;
		border-radius: 12px;
		font-size: 1.25rem;
		font-weight: 700;
		cursor: pointer;
		transition: all 0.3s;
	}

	.start-quiz-btn:hover {
		transform: translateY(-2px);
		box-shadow: 0 8px 20px rgba(59, 130, 246, 0.4);
	}

	.quiz-content {
		display: flex;
		flex-direction: column;
		gap: 2rem;
	}

	.question-card {
		background: #f7fafc;
		padding: 2rem;
		border-radius: 16px;
	}

	.question-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 1rem;
	}

	.question-number {
		font-weight: 700;
		color: #667eea;
		font-size: 0.875rem;
	}

	.result-badge {
		padding: 0.25rem 0.75rem;
		border-radius: 12px;
		font-size: 0.875rem;
		font-weight: 700;
	}

	.result-badge.correct {
		background: #d1fae5;
		color: #065f46;
	}

	.result-badge.incorrect {
		background: #fee2e2;
		color: #991b1b;
	}

	.question-card h3 {
		color: #2d3748;
		font-size: 1.125rem;
		margin-bottom: 1.5rem;
		font-weight: 600;
		line-height: 1.5;
	}

	.options {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	.option {
		display: flex;
		align-items: center;
		gap: 1rem;
		padding: 1rem 1.25rem;
		background: white;
		border: 2px solid #e5e7eb;
		border-radius: 12px;
		cursor: pointer;
		transition: all 0.2s;
		position: relative;
	}

	.option:hover {
		border-color: #667eea;
		background: #fafbff;
	}

	.option.selected {
		border-color: #667eea;
		background: #f0f4ff;
	}

	.option.correct {
		border-color: #10b981;
		background: #d1fae5;
	}

	.option.incorrect {
		border-color: #dc2626;
		background: #fee2e2;
	}

	.option input[type="radio"] {
		width: 20px;
		height: 20px;
		cursor: pointer;
	}

	.option-text {
		flex: 1;
		color: #2d3748;
		font-weight: 500;
	}

	.check-mark {
		color: #10b981;
		font-size: 1.5rem;
		font-weight: bold;
	}

	.explanation {
		margin-top: 1.5rem;
		padding: 1.25rem;
		background: #fef3c7;
		border-left: 4px solid #f59e0b;
		border-radius: 8px;
		color: #78350f;
		line-height: 1.6;
	}

	.submit-quiz-btn {
		padding: 1.25rem 2.5rem;
		background: linear-gradient(135deg, #667eea, #764ba2);
		color: white;
		border: none;
		border-radius: 12px;
		font-size: 1.125rem;
		font-weight: 700;
		cursor: pointer;
		transition: all 0.3s;
		align-self: center;
	}

	.submit-quiz-btn:hover:not(:disabled) {
		transform: translateY(-2px);
		box-shadow: 0 8px 20px rgba(102, 126, 234, 0.4);
	}

	.submit-quiz-btn:disabled {
		opacity: 0.5;
		cursor: not-allowed;
	}

	.quiz-results {
		text-align: center;
		padding: 2rem;
	}

	.score-display {
		background: white;
		padding: 2rem;
		border-radius: 16px;
		margin-bottom: 1.5rem;
		border: 3px solid #e5e7eb;
	}

	.score-display.passing {
		border-color: #10b981;
		background: #d1fae5;
	}

	.score-number {
		font-size: 4rem;
		font-weight: 800;
		background: linear-gradient(135deg, #667eea, #764ba2);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
		line-height: 1;
		margin-bottom: 0.5rem;
	}

	.score-display.passing .score-number {
		background: linear-gradient(135deg, #10b981, #059669);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.score-label {
		font-size: 1.25rem;
		font-weight: 600;
		color: #2d3748;
	}

	.retry-btn {
		padding: 1rem 2rem;
		background: white;
		color: #667eea;
		border: 2px solid #667eea;
		border-radius: 12px;
		font-weight: 700;
		cursor: pointer;
		transition: all 0.2s;
	}

	.retry-btn:hover {
		background: #667eea;
		color: white;
	}

	/* Reflection Section */
	.reflection-section {
		background: #faf5ff;
		border-radius: 20px;
		padding: 2.5rem;
		margin-bottom: 2rem;
		border: 3px solid #e9d5ff;
	}

	.reflection-section h2 {
		color: #6b21a8;
		margin-bottom: 0.5rem;
	}

	.reflection-section > p {
		color: #7c3aed;
		margin-bottom: 1rem;
	}

	.save-status {
		color: #059669 !important;
		font-size: 0.875rem !important;
		font-weight: 600 !important;
		margin-bottom: 1.5rem !important;
	}

	.reflection-input {
		margin-bottom: 2rem;
	}

	.reflection-input label {
		display: block;
		font-weight: 600;
		color: #5b21b6;
		margin-bottom: 0.75rem;
	}

	.required {
		color: #dc2626;
		margin-right: 0.25rem;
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
		line-height: 1.6;
	}

	.reflection-input textarea:focus {
		outline: none;
		border-color: #a78bfa;
	}

	.char-count {
		text-align: right;
		font-size: 0.8125rem;
		color: #9333ea;
		margin-top: 0.5rem;
	}

	.reflection-note {
		background: white;
		padding: 1.25rem;
		border-radius: 12px;
		color: #6b21a8;
		font-size: 0.9375rem;
		line-height: 1.6;
		border-left: 4px solid #a78bfa;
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

	.completion-note {
		margin-top: 1rem;
		color: #059669;
		font-weight: 600;
	}

	.requirements {
		background: #fef3c7;
		padding: 2rem;
		border-radius: 16px;
		text-align: left;
		margin-bottom: 1.5rem;
	}

	.requirements h3 {
		color: #92400e;
		margin-bottom: 1rem;
		font-size: 1.125rem;
	}

	.requirements ul {
		list-style: none;
		margin-left: 0;
	}

	.requirements li {
		padding: 0.75rem 0;
		color: #78350f;
		font-weight: 600;
		font-size: 1.0625rem;
	}

	.requirements li.done {
		color: #059669;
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

		.content-section {
			padding: 1.5rem;
		}

		.quiz-section {
			padding: 1.5rem;
		}

		.comparison-grid {
			grid-template-columns: 1fr;
		}
	}
</style>