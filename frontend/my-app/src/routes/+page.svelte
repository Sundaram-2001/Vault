<script>
	let step = $state('email');
	let email = $state('');
	let otp = $state('');

	/** @type {HTMLInputElement | undefined} */
	let otpInputEl = $state();

	const features = [
		'Zero-knowledge local encryption',
		'Guest-machine safe (auto-clears clipboard)',
		'Accessible from any web browser'
	];

	/** @param {SubmitEvent} e */
	function submitEmail(e) {
		e.preventDefault();
		step = 'otp';
	}

	/** @param {SubmitEvent} e */
	function submitOtp(e) {
		e.preventDefault();
	}

	function backToEmail() {
		step = 'email';
		otp = '';
	}
</script>

<svelte:head>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="" />
	<link
		href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<div class="page">
	<header>
		<div class="logo"><span class="logo-mark">V</span>Vault</div>
		<nav><a href="mailto:hello@vault.app">Get in Touch</a></nav>
	</header>

	<main>
		<h1>Vault</h1>
		<p class="tagline">Get access to your passwords on any system you want, anywhere, anytime.</p>

		<div class="auth-container">
			{#if step === 'email'}
				<form onsubmit={submitEmail} class="auth-form">
					<input
						id="vault-email"
						type="email"
						required
						placeholder="Enter your email"
						bind:value={email}
					/>
					<button type="submit" class="primary">Submit</button>
				</form>
			{:else}
				<form onsubmit={submitOtp} class="auth-form otp-form">
					<div class="otp-header">
						<label for="vault-otp">Enter the 6-digit code</label>
						<span class="email-chip">{email || 'you@example.com'}</span>
					</div>
					<input
						id="vault-otp"
						class="otp-input"
						type="text"
						inputmode="numeric"
						autocomplete="one-time-code"
						maxlength="6"
						placeholder="• • • • • •"
						bind:value={otp}
					/>
					<button type="submit" class="primary">Verify &amp; Unlock</button>
					<button type="button" class="ghost-button" onclick={backToEmail}>Edit email</button>
				</form>
			{/if}
		</div>

		<div class="features">
			{#each features as feature}
				<div class="feature-item"><span class="check-icon">✓</span>{feature}</div>
			{/each}
		</div>
	</main>

	<footer>made with sundaram and claude</footer>
</div>

<style>
	:global(body) {
		margin: 0;
		background: #ffffff;
	}

	:global(a) {
		color: #475569;
		text-decoration: none;
	}

	:global(a:hover) {
		color: #0f172a;
	}

	@keyframes vFade {
		from {
			opacity: 0;
			transform: translateY(6px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	.page {
		min-height: 100vh;
		display: flex;
		flex-direction: column;
		background: #ffffff;
		font-family: 'Inter', system-ui, sans-serif;
		color: #0f172a;
	}

	header {
		padding: 28px 40px;
		display: flex;
		align-items: center;
		justify-content: space-between;
	}

	.logo {
		display: flex;
		align-items: center;
		gap: 9px;
		font-size: 17px;
		font-weight: 700;
		letter-spacing: -0.02em;
	}

	.logo-mark {
		width: 22px;
		height: 22px;
		border-radius: 6px;
		background: #0f172a;
		color: #fff;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		font-family: 'Geist Mono', ui-monospace, monospace;
		font-size: 12px;
		font-weight: 500;
	}

	nav {
		display: flex;
		gap: 26px;
		font-size: 14px;
	}

	main {
		flex: 1;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		padding: 40px;
		text-align: center;
	}

	h1 {
		margin: 0 0 16px;
		font-size: 44px;
		font-weight: 700;
		letter-spacing: -0.035em;
		line-height: 1.05;
	}

	.tagline {
		margin: 0 0 40px;
		font-size: 17px;
		line-height: 1.5;
		color: #475569;
		max-width: 480px;
	}

	.auth-container {
		width: 100%;
		max-width: 380px;
	}

	.auth-form {
		display: flex;
		flex-direction: column;
		gap: 10px;
		text-align: left;
		animation: vFade 0.3s ease;
	}

	.otp-form {
		gap: 12px;
	}

	.auth-form input[type='email'] {
		width: 100%;
		height: 46px;
		padding: 0 14px;
		background: #ffffff;
		border: 1px solid #e2e8f0;
		border-radius: 10px;
		color: #0f172a;
		font-size: 15px;
		font-family: inherit;
		outline: none;
	}

	.auth-form input[type='email']::placeholder {
		color: #94a3b8;
		opacity: 1;
	}

	.auth-form input[type='email']:focus {
		border-color: #94a3b8;
		box-shadow: 0 0 0 3px rgba(15, 23, 42, 0.06);
	}

	button.primary {
		width: 100%;
		height: 46px;
		background: #0f172a;
		color: #ffffff;
		border: none;
		border-radius: 10px;
		font-size: 15px;
		font-weight: 600;
		font-family: inherit;
		cursor: pointer;
	}

	button.primary:hover {
		background: #1e293b;
	}

	.otp-header {
		display: flex;
		align-items: baseline;
		justify-content: space-between;
	}

	.otp-header label {
		font-size: 13px;
		font-weight: 500;
		color: #334155;
	}

	.email-chip {
		font-size: 12px;
		color: #94a3b8;
		font-family: 'Geist Mono', ui-monospace, monospace;
	}

	.otp-input {
		width: 100%;
		height: 52px;
		background: #f8fafc;
		border: 1px solid #e2e8f0;
		border-radius: 10px;
		font-family: 'Geist Mono', ui-monospace, monospace;
		font-size: 20px;
		color: #0f172a;
		text-align: center;
		letter-spacing: 0.5em;
		outline: none;
	}

	.otp-input::placeholder {
		color: #cbd5e1;
		letter-spacing: 0.5em;
	}

	.otp-input:focus {
		border-color: #0f172a;
		box-shadow: 0 0 0 3px rgba(15, 23, 42, 0.06);
	}

	.ghost-button {
		width: 100%;
		height: 30px;
		background: transparent;
		color: #94a3b8;
		border: none;
		font-size: 13px;
		font-family: inherit;
		cursor: pointer;
	}

	.ghost-button:hover {
		color: #475569;
	}

	.features {
		display: flex;
		flex-direction: column;
		gap: 12px;
		margin-top: 44px;
		text-align: left;
	}

	.feature-item {
		display: flex;
		align-items: center;
		gap: 11px;
		font-size: 14px;
		color: #475569;
	}

	.check-icon {
		width: 18px;
		height: 18px;
		border-radius: 999px;
		border: 1px solid #e2e8f0;
		background: #f8fafc;
		color: #0f172a;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		font-size: 10px;
	}

	footer {
		padding: 24px;
		text-align: center;
		font-size: 12.5px;
		color: #94a3b8;
		font-family: 'Geist Mono', ui-monospace, monospace;
	}
</style>
