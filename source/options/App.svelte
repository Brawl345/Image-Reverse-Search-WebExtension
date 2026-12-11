<script lang="ts">
  import { onMount } from 'svelte';
  import { MediaQuery } from 'svelte/reactivity';
  import { getMessage } from '../utils';
  import Form from './components/Form.svelte';
  import { options } from './stores/options-store';

  let doneLoading = $state(false);
  let extensionVersion = $state('');

  onMount(async () => {
    document.title = `${getMessage('extensionName')} | ${getMessage('optionsPageTitle')}`;
    extensionVersion = chrome.runtime.getManifest().version;
    await options.loadFromStorage();
    doneLoading = true;
  });

  const isDarkMode = new MediaQuery('prefers-color-scheme: dark');
  $effect(() => {
    document.documentElement.dataset.bsTheme = isDarkMode.current ? 'dark' : 'light';
  });
</script>

<main class="container mt-3">
  {#if doneLoading}
    <h1 class="text-center">{getMessage('extensionName')}</h1>

    <div class="p-3 bg-body-tertiary">
      <Form />
    </div>
  {:else}
    <p class="h1">...</p>
  {/if}

  <p class="text-end small">
    <small
      ><a
        href="https://p.nyanya.de/reverse-image-search-privacy-policy.html"
        target="_blank"
        rel="noopener noreferrer">{getMessage('privacyPolicy')}</a
      ></small
    >
    -
    <small>{getMessage('version', [extensionVersion])}</small>
  </p>
</main>
