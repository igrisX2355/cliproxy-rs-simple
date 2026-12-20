<script lang="ts">
  import { store } from "../store.svelte";
  import { readPath, label, withPriorities, type Data } from "../core";

  type Provider = { family: string; index: number; name: string; base: string; priority: number; models: string[] };
  const routeRows = $derived.by(() => {
    const config = store.config.data || {};
    const byModel = new Map<string, Provider[]>();
    const apiKeys = readPath(config, "api-keys", {}) as Record<string, Data[]>;
    for (const [family, groups] of Object.entries(apiKeys)) {
      groups.forEach((group, index) => {
        if (group.disabled) return;
        for (const model of (group.models || []) as Data[]) {
          const upstream = String(model.name || "").trim();
          if (!upstream) continue;
          const clientModel = String(model.alias || upstream).trim();
          if (!clientModel) continue;
          const providers = byModel.get(clientModel) || [];
          const existing = providers.find((p) => p.family === family && p.index === index);
          if (existing) {
            if (!existing.models.includes(upstream)) existing.models.push(upstream);
          } else {
            providers.push({
              family,
              index,
              name: String(group.name || label(family)),
              base: String(group["base-url"] || "provider default"),
              priority: Number(group.priority || 0),
              models: [upstream],
            });
          }
          byModel.set(clientModel, providers);
        }
      });
    }
    return [...byModel.entries()].map(([model, providers]) => ({
      model,
      providers: providers.sort((a, b) => b.priority - a.priority || a.name.localeCompare(b.name)),
    })).sort((a, b) => a.model.localeCompare(b.model));
  });

  async function move(model: string, from: number, to: number) {
    const route = routeRows.find((r) => r.model === model);
    if (!route || to < 0 || to >= route.providers.length) return;
    const reordered = [...route.providers];
    const [picked] = reordered.splice(from, 1);
    reordered.splice(to, 0, picked);
    const families = new Map<string, Array<[number, number]>>();
    for (const [priority, p] of reordered.entries()) {
      const updates = families.get(p.family) || [];
      updates.push([p.index, reordered.length - priority]);
      families.set(p.family, updates);
    }
    await store.act(async () => {
      for (const [family, updates] of families) {
        const before = readPath(store.config.data || {}, `api-keys/${family}`, []) as Data[];
        const next = withPriorities(before, updates);
        await store.replace(`api-keys/${family}`, before, next);
      }
    }, "Fallback order updated.");
  }
</script>

<div class="head"><h1>Model routes</h1><a class="key primary" href="#providers">Add provider</a></div>
<p class="muted">A CliPro model ID is the name Codex and OpenCode use. Providers with the same ID form a fallback chain. Higher priority runs first.</p>

{#if routeRows.length}
  <div class="list">
    {#each routeRows as route (route.model)}
      <section class="section">
        <div class="section-head"><h2><code>{route.model}</code></h2><span class="legend">{route.providers.length} provider{route.providers.length === 1 ? "" : "s"}</span></div>
        {#if route.providers.length > 1}<p class="legend">Move providers to change their fallback order. Priority is shared by all models in a provider.</p>{/if}
        <ol class="list">
          {#each route.providers as provider, i (provider.family + provider.index)}
            <li class="item">
              <span class="num">{i + 1}</span>
              <strong class="grow">{provider.name}</strong>
              <span class="legend">{label(provider.family)} · upstream model {provider.models.join(' / ')} · {provider.base} · priority {provider.priority}</span>
              <button class="key small" aria-label={`Move ${provider.name} up`} disabled={store.busy || i === 0} onclick={() => move(route.model, i, i - 1)}>Up</button>
              <button class="key small" aria-label={`Move ${provider.name} down`} disabled={store.busy || i === route.providers.length - 1} onclick={() => move(route.model, i, i + 1)}>Down</button>
            </li>
          {/each}
        </ol>
      </section>
    {/each}
  </div>
{:else}
  <div class="state">
    <div class="row"><span class="lamp off"></span>No provider models yet</div>
    <p>Add a provider and its model ID. Add another provider with the same CliPro model ID to create a fallback.</p>
    <a class="key primary" href="#providers">Add your first provider</a>
  </div>
{/if}
