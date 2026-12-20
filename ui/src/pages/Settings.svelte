<script lang="ts">
  import { clients, store } from "../store.svelte";
</script>

<div class="head"><h1>Settings</h1></div>
<section class="section">
  <div class="section-head"><h2>Client setup</h2></div>
  <p class="muted">Choose which coding client CliPro prepares. This choice is saved in this browser.</p>
  <div class="seg" role="group" aria-label="Client setup">
    {#each clients as client}
      <button aria-pressed={store.client === client} onclick={() => store.chooseClient(client)}>{client}</button>
    {/each}
  </div>
</section>
