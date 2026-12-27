<script lang="ts">
	import { onMount } from 'svelte';
	import {
		ApiError,
		getMe,
		mfaSetup,
		mfaVerify,
		mfaDisable,
		type MfaSetupResponse
	} from '$lib/api';

	let enabled: boolean | null = $state(null);
	let setup: MfaSetupResponse | null = $state(null);
	let disabling = $state(false);
	let password = $state('');
	let code = $state('');
	let busy = $state(false);
	let error: string | null = $state(null);

	async function run(action: () => Promise<void>) {
		busy = true;
		error = null;
		try {
			await action();
		} catch (e) {
			error = e instanceof ApiError ? e.message : 'Something went wrong';
		} finally {
			busy = false;
		}
	}

	function reset() {
		setup = null;
		disabling = false;
		password = '';
		code = '';
		error = null;
	}

	const load = () =>
		run(async () => {
			enabled = (await getMe()).mfa_enabled;
		});

	const startSetup = () =>
		run(async () => {
			setup = await mfaSetup();
		});

	function handleConfirm(event: SubmitEvent) {
		event.preventDefault();
		run(async () => {
			if (setup) {
				await mfaVerify({ secret: setup.secret, password, code });
				enabled = true;
			} else {
				await mfaDisable({ password, code });
				enabled = false;
			}
			reset();
		});
	}

	onMount(load);
</script>

{#snippet confirmForm(submitLabel: string)}
	<form onsubmit={handleConfirm}>
		<label>
			Password
			<input type="password" bind:value={password} required autocomplete="current-password" />
		</label>
		<label>
			6-digit code
			<input
				type="text"
				bind:value={code}
				required
				inputmode="numeric"
				autocomplete="one-time-code"
			/>
		</label>
		<div class="actions">
			<button type="submit" disabled={busy}>{submitLabel}</button>
			<button type="button" class="secondary" onclick={reset} disabled={busy}>Cancel</button>
		</div>
	</form>
{/snippet}

<section>
	<h2>Two-factor authentication</h2>
	<p class="hint">
		Asks for a code from an authenticator app when you log in. API tokens keep working without one.
	</p>

	{#if setup}
		<p>Scan this with your authenticator app, then enter the code it shows.</p>
		<img src="data:image/png;base64,{setup.qr_code}" alt="QR code for your authenticator app" />
		<p class="hint">Can't scan it? Enter this key instead: <code>{setup.secret}</code></p>
		{@render confirmForm('Turn on')}
	{:else if disabling}
		<p>Confirm with your password and a current code.</p>
		{@render confirmForm('Turn off')}
	{:else if enabled}
		<p><strong>On</strong></p>
		<button type="button" class="secondary" onclick={() => (disabling = true)}>Turn off</button>
	{:else if enabled === false}
		<button type="button" onclick={startSetup} disabled={busy}>Set up</button>
	{:else if error}
		<button type="button" class="secondary" onclick={load}>Try again</button>
	{:else}
		<p>Loading…</p>
	{/if}

	{#if error}
		<p class="error" role="alert">{error}</p>
	{/if}
</section>

<style>
	section {
		margin-bottom: 2.5rem;
	}
	h2 {
		margin: 0 0 0.25rem;
		font-size: 1.1rem;
	}
	p {
		font-size: 0.9rem;
	}
	.hint {
		margin: 0 0 1rem;
		color: #666;
		font-size: 0.85rem;
		max-width: 56ch;
	}
	img {
		display: block;
		width: 200px;
		height: 200px;
		margin-bottom: 0.75rem;
	}
	code {
		overflow-wrap: anywhere;
		user-select: all;
	}
	form {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
		max-width: 320px;
	}
	label {
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
		font-size: 0.875rem;
	}
	.actions {
		display: flex;
		gap: 0.5rem;
	}
	.secondary {
		background: transparent;
		border: 1px solid #ccc;
		color: #1f2430;
	}
	.error {
		color: #b91c1c;
	}
</style>
