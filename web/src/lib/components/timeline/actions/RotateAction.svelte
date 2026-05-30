<script lang="ts">
  import MenuOption from '$lib/components/shared-components/context-menu/MenuOption.svelte';
  import { assetMultiSelectManager } from '$lib/managers/asset-multi-select-manager.svelte';
  import { editAsset } from '@immich/sdk';
  import { IconButton, toastManager } from '@immich/ui';
  import { mdiRotateLeft, mdiRotateRight, mdiTimerSand } from '@mdi/js';
  import { t } from 'svelte-i18n';

  type Props = {
    menuItem?: boolean;
    direction: 'left' | 'right';
    onRotate?: (assetIds: string[]) => void;
  };

  let { menuItem = false, direction, onRotate }: Props = $props();

  let text = $derived(direction === 'left' ? $t('editor_rotate_left') : $t('editor_rotate_right'));
  let icon = $derived(direction === 'left' ? mdiRotateLeft : mdiRotateRight);
  let loading = $state(false);

  const handleRotate = async () => {
    const assets = assetMultiSelectManager.ownedAssets.filter((asset) => asset.isImage);
    if (assets.length === 0) {
      toastManager.warning($t('no_images_selected'));
      return;
    }

    loading = true;
    const angle = direction === 'left' ? 270 : 90;
    const succeededIds: string[] = [];
    const failedIds: string[] = [];

    for (const asset of assets) {
      try {
        await editAsset({
          id: asset.id,
          assetEditsCreateDto: {
            edits: [{ action: 'rotate', parameters: { angle } }],
          },
        });
        succeededIds.push(asset.id);
      } catch {
        failedIds.push(asset.id);
      }
    }

    if (succeededIds.length > 0) {
      toastManager.primary($t('rotate_success_count', { values: { count: succeededIds.length } }));
      onRotate?.(succeededIds);
    }
    if (failedIds.length > 0) {
      toastManager.danger($t('rotate_error_count', { values: { count: failedIds.length } }));
    }

    assetMultiSelectManager.clear();
    loading = false;
  };
</script>

{#if menuItem}
  <MenuOption {text} {icon} onClick={handleRotate} />
{/if}

{#if !menuItem}
  {#if loading}
    <IconButton
      shape="round"
      color="secondary"
      variant="ghost"
      aria-label={$t('loading')}
      icon={mdiTimerSand}
      onclick={() => {}}
    />
  {:else}
    <IconButton shape="round" color="secondary" variant="ghost" aria-label={text} {icon} onclick={handleRotate} />
  {/if}
{/if}
