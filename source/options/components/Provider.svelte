<script lang="ts">
  import { untrack } from 'svelte';
  import { fly, slide } from 'svelte/transition';
  import { base64EncodeIcon, getMessage, isFirefox } from '../../utils';
  import { options } from '../stores/options-store';

  interface Props {
    index: number;
    onDragStart: (index: number) => void;
    onDragEnd: () => void;
  }

  let { index, onDragStart, onDragEnd }: Props = $props();

  const isPost = $derived($options.storageProviders[index].method === 'POST');
  const iconUrl = $derived(getIcon($options.storageProviders[index].icon));

  let isDragging = $state(false);

  const handleDragStart = () => {
    isDragging = true;
    onDragStart(index);
  };

  const handleDragEnd = () => {
    isDragging = false;
    onDragEnd();
  };

  let showAdvanced = $state(
    untrack(() => {
      const provider = $options.storageProviders[index];
      return provider.stripProtocol || provider.doNotEncodeUrl || provider.method === 'POST';
    }),
  );
  let errorMsg: string | null = $state(null);

  const hideAlert = () => {
    errorMsg = null;
  };

  function getIcon(icon: string) {
    if (icon.startsWith('icons/')) {
      return chrome.runtime.getURL(icon);
    }
    return icon;
  }

  const uploadIcon = () => {
    if (!isFirefox) {
      errorMsg = getMessage('msgIconUploadNotSupported');
      return;
    }

    const fileInput = document.createElement('input');
    fileInput.type = 'file';
    fileInput.accept = 'image/*';

    fileInput.addEventListener('change', () => {
      if (!fileInput.files || fileInput.files.length === 0) {
        return;
      }
      errorMsg = null;

      const file = fileInput.files[0];
      if (!file.type.startsWith('image/')) {
        errorMsg = getMessage('msgIconUploadNotImage');
        return;
      }

      const tmpImg = new Image();

      tmpImg.addEventListener('error', () => {
        errorMsg = getMessage('msgIconUploadNotImage');
      });

      tmpImg.addEventListener('load', () => {
        if (tmpImg.naturalHeight !== tmpImg.naturalWidth) {
          errorMsg = getMessage('msgIconUploadNotSquareImage');
          return;
        }

        const canvas = document.createElement('canvas');
        canvas.width = 24;
        canvas.height = 24;

        const ctx = canvas.getContext('2d');
        if (!ctx) {
          errorMsg = getMessage('msgIconUploadNotImage');
          return;
        }
        ctx.drawImage(tmpImg, 0, 0, 24, 24);

        $options.storageProviders[index].icon = base64EncodeIcon(ctx);
      });

      tmpImg.src = URL.createObjectURL(file);
    });

    fileInput.click();
  };
</script>

<fieldset
  class="input-group provider-item"
  class:dragging={isDragging}
  name="storageProviders"
  transition:fly
  draggable="true"
  ondragstart={handleDragStart}
  ondragend={handleDragEnd}
>
  <div
    class="drag-handle input-group-text"
    role="button"
    tabindex="0"
    aria-label={getMessage('dragToReorder')}
  >
    ⋮⋮
  </div>
  <div class="input-group-text">
    <input
      class="form-check-input"
      type="checkbox"
      name="selected"
      bind:checked={$options.storageProviders[index].selected}
    />
  </div>
  <div class="input-group-text">
    <!-- svelte-ignore a11y_click_events_have_key_events, a11y_no_noninteractive_element_interactions -->
    <img class="pointer" alt="Icon" width="24" height="24" src={iconUrl} onclick={uploadIcon} />
  </div>
  <input
    class="form-control"
    type="text"
    name="name"
    placeholder={getMessage('providerNamePlaceholder')}
    required
    minlength="2"
    maxlength="15"
    bind:value={$options.storageProviders[index].name}
  />
  <input
    class="form-control w-50"
    type="url"
    name="url"
    placeholder={isPost
      ? getMessage('providerURLPlaceholderPOST')
      : getMessage('providerURLPlaceholder')}
    required
    pattern={isPost ? 'https?:\/\/.*' : 'https?:\/\/.*%s.*'}
    bind:value={$options.storageProviders[index].url}
  />
  <button
    class="btn btn-sm"
    class:btn-outline-secondary={!showAdvanced}
    class:btn-secondary={showAdvanced}
    type="button"
    onclick={() => (showAdvanced = !showAdvanced)}
    >⚙
  </button>
  <button
    class="btn btn-sm btn-outline-danger"
    type="button"
    onclick={() => options.removeProvider(index)}
    >❌
  </button>
</fieldset>

<div class:mt-2={showAdvanced}>
  {#if showAdvanced}
    <div class="row" transition:slide>
      <div class="col">
        <div class="form-check form-check-inline">
          <label class="form-check-label">
            <input
              bind:checked={$options.storageProviders[index].doNotEncodeUrl}
              class="form-check-input"
              type="checkbox"
              name="doNotEncodeUrl"
            />
            {getMessage('doNotEncodeUrlLabel')}
          </label>
        </div>

        <div class="form-check form-check-inline">
          <label class="form-check-label">
            <input
              bind:checked={$options.storageProviders[index].stripProtocol}
              class="form-check-input"
              type="checkbox"
              name="stripProtocol"
            />
            {getMessage('stripProtocolLabel')}
          </label>
        </div>
      </div>
    </div>

    <div class="row mt-2" transition:slide>
      <div class="col-md-3">
        <label class="form-label" for="method-{index}">
          {getMessage('httpMethodLabel')}
        </label>
        <select
          id="method-{index}"
          class="form-select form-select-sm"
          bind:value={$options.storageProviders[index].method}
          name="method"
        >
          <option value="GET">GET</option>
          <option value="POST">POST</option>
        </select>
      </div>

      {#if isPost}
        <div class="col-md-4">
          <label class="form-label" for="postFieldName-{index}">
            {getMessage('postFieldNameLabel')}
          </label>
          <input
            id="postFieldName-{index}"
            class="form-control form-control-sm"
            type="text"
            name="postFieldName"
            placeholder="url"
            bind:value={$options.storageProviders[index].postFieldName}
          />
        </div>

        <div class="col-md-5">
          <label class="form-label" for="contentType-{index}">
            {getMessage('contentTypeLabel')}
          </label>
          <select
            id="contentType-{index}"
            class="form-select form-select-sm"
            bind:value={$options.storageProviders[index].contentType}
            name="contentType"
          >
            <option value="application/x-www-form-urlencoded"
              >application/x-www-form-urlencoded</option
            >
            <option value="multipart/form-data">multipart/form-data</option>
          </select>
        </div>
      {/if}
    </div>
  {/if}
</div>

{#if errorMsg !== null}
  <div class="row mt-3" transition:fly>
    <div class="col">
      <div class="alert alert-danger alert-dismissible" role="alert">
        {errorMsg}
        <button
          type="button"
          class="btn-close"
          data-bs-dismiss="alert"
          aria-label="Close"
          onclick={hideAlert}
          >&nbsp;
        </button>
      </div>
    </div>
  </div>
{/if}
