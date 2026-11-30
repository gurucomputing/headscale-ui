<script>
	import { newPreAuthKey, getPreauthKeys } from '$lib/common/apiFunctions.svelte';
	import { PreAuthKey, User } from '$lib/common/classes';
	import { fade } from 'svelte/transition';
  import { alertStore } from '$lib/common/stores';
	let currentTime = new Date();
	let minDate = new Date(currentTime.setMinutes(currentTime.getMinutes() + 60 - currentTime.getTimezoneOffset())).toISOString().slice(0, 16);

	export let newPreAuthKeyShow = false;
	export let user = new User();
  export let keyList = [new PreAuthKey];
	let expiry = minDate;
	let reusable = false;
	let ephemeral = false;
	// full key from the create response; headscale only shows it in full once
	let createdKey = '';
	let copied = false;
	const COPIED_LABEL_MS = 5000;
	/** @type {ReturnType<typeof setTimeout> | undefined} */
	let copiedTimer;

	function NewPreAuthKeyAction() {
    let formattedDate = new Date(expiry).toISOString();
		newPreAuthKey(user.id, formattedDate, reusable, ephemeral)
			.then((key) => {
				createdKey = key;
				getPreauthKeysAction();
			})
			.catch((error) => {
				$alertStore = error;
			});
	}

	async function copyKeyAction() {
		try {
			await navigator.clipboard.writeText(createdKey);
			copied = true;
			// restart the timer so repeated clicks keep "Copied" for the full duration
			clearTimeout(copiedTimer);
			copiedTimer = setTimeout(() => (copied = false), COPIED_LABEL_MS);
		} catch {
			// navigator.clipboard is unavailable outside secure contexts (plain HTTP)
			$alertStore = 'Copy failed (clipboard requires HTTPS); select the key and copy it manually';
		}
	}

  function getPreauthKeysAction() {
		getPreauthKeys(user.id)
			.then((keys) => {
				keyList = keys;
			})
			.catch((error) => {
				$alertStore = error;
			});
	}
</script>

<div in:fade|global class="card-pending">
	{#if createdKey}
	<div class="w-full p-2">
		<p class="mb-2 font-bold">Copy this key now. It will not be shown again.</p>
		<div class="flex flex-wrap items-center gap-2">
			<code class="border p-1 rounded select-all break-all">{createdKey}</code>
			<button on:click={copyKeyAction} type="button" class="btn btn-sm btn-primary capitalize">{copied ? 'Copied' : 'Copy'}</button>
			<button
				on:click={() => {
					newPreAuthKeyShow = false;
				}}
				type="button"
				class="btn btn-sm btn-secondary capitalize">Done</button
			>
		</div>
	</div>
	{:else}
	<form on:submit|preventDefault={NewPreAuthKeyAction}>
		<table class="table table-compact w-full">
			<tbody>
				<tr>
					<th>Expiry:</th>
					<td><input bind:value={expiry} class="border rounded px-2" type="datetime-local" required min={minDate} /><br /></td>
				</tr>
				<tr>
					<th>Reusable:</th>
					<td>
						<input type="checkbox" bind:checked={reusable} class="checkbox checkbox-sm text-base-content" />
					</td>
				</tr>
				<tr>
					<th>Ephemeral:</th>
					<td>
						<input type="checkbox" bind:checked={ephemeral} class="checkbox checkbox-sm text-base-content" />
					</td>
				</tr>
			</tbody>
		</table>
		<button class="btn btn-sm m-3 btn-primary capitalize">Create Preauth Key</button>
		<button
			on:click={() => {
				newPreAuthKeyShow = false;
			}}
			type="button"
			class="btn btn-sm m-1 btn-secondary capitalize">Cancel</button
		>
	</form>
	{/if}
</div>
