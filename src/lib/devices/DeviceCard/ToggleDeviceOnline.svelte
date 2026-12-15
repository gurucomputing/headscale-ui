<script lang="ts">
	import { Device } from '$lib/common/classes';
	import { getDevices, setDeviceOnline } from '$lib/common/apiFunctions.svelte';
	import { alertStore } from '$lib/common/stores.js';

	export let device = new Device();
	let busy = false;

	// A node is considered temporarily offline when its expiry is in the past.
	// Normal nodes here have expiry === null (never expire).
	$: isOffline = device.expiry ? new Date(device.expiry).getTime() <= Date.now() : false;

	async function toggleDevice() {
		// online -> offline (false), offline -> online (true)
		const targetOnline = isOffline;
		busy = true;
		try {
			await setDeviceOnline(device.id, targetOnline);
			await getDevices();
			// The node may need a moment to reconnect after being brought back online.
			setTimeout(() => getDevices(), 1500);
		} catch (error) {
			$alertStore = error instanceof Error ? error.message : String(error);
		} finally {
			busy = false;
		}
	}
</script>

<button
	type="button"
	role="switch"
	aria-checked={!isOffline}
	aria-label={isOffline ? 'Offline, click to bring online' : 'Online, click to take offline'}
	class="toggle-switch {isOffline ? 'is-off' : 'is-on'}"
	disabled={busy}
	title={isOffline ? 'Bring this device back online (device is kept)' : 'Temporarily take this device offline (device is kept)'}
	on:click|stopPropagation={toggleDevice}
>
	<span class="toggle-knob" aria-hidden="true"></span>
	<span class="toggle-label">{isOffline ? 'Offline' : 'Online'}</span>
</button>

<style>
	.toggle-switch {
		position: relative;
		display: inline-block;
		width: 74px;
		height: 26px;
		padding: 0;
		border: 0;
		border-radius: 9999px;
		margin-right: 0.5rem;
		vertical-align: middle;
		cursor: pointer;
		background: #9ca3af;
		transition: background-color 0.2s ease;
	}

	.toggle-switch.is-on {
		background: var(--fallback-p, oklch(var(--p) / 1));
	}

	.toggle-switch:disabled {
		cursor: wait;
		opacity: 0.65;
	}

	.toggle-knob {
		position: absolute;
		top: 3px;
		left: 3px;
		width: 20px;
		height: 20px;
		border-radius: 9999px;
		background: #ffffff;
		box-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
		transition: transform 0.2s ease;
	}

	.toggle-switch.is-on .toggle-knob {
		transform: translateX(48px);
	}

	.toggle-label {
		position: absolute;
		top: 0;
		bottom: 0;
		width: 48px;
		display: flex;
		align-items: center;
		justify-content: center;
		color: #ffffff;
		font-size: 11px;
		font-weight: 500;
		line-height: 1;
		pointer-events: none;
		user-select: none;
	}

	.toggle-switch.is-on .toggle-label {
		left: 3px;
	}

	.toggle-switch.is-off .toggle-label {
		right: 3px;
	}
</style>
