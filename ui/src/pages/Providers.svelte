<script lang="ts">
  import { store, Res, every } from "../store.svelte";
  import { api, missing, text } from "../api";
  import { readPath, label, mask, sum, type Data, type Buckets } from "../core";
  import Grille from "../Grille.svelte";
  import Load from "../Load.svelte";

  const families = ["claude", "codex", "gemini", "vertex", "openai-compatibility", "interactions", "xai", "meta"];
  let family = $state("openai-compatibility"),
    reveal = $state(false);
  const blank = { name: "", url: "", key: "", model: "", alias: "", priority: "0" };
  let form = $state({ ...blank });
  const usage = new Res<Data>(() => api("/observability/usage/api-keys"));
  usage.load();
  $effect(() => every(15_000, () => usage.load(true)));
  const groups = $derived(readPath(store.config.data || {}, `api-keys/${family}`, []) as Data[]);
  const compat = $derived(family === "openai-compatibility");
  /** Usage is keyed by provider (or compat group name) and "base-url|api-key". */
  function traffic(group: Data, k: Data): Buckets | null {
    const byKey = usage.data?.[compat ? String(group.name || "").toLowerCase() : family];
    const hit = byKey?.[`${group["base-url"] || ""}|${k["api-key"]}`];
    if (!hit) return null;
    const rows: Data[] = hit.recent_requests || [];
    return { total: rows.map((b) => (b.success || 0) + (b.failed || 0)), failed: rows.map((b) => b.failed || 0) };
  }
  const max = $derived(
    Math.max(1, ...groups.flatMap((g) => (g.keys || []).flatMap((k: Data) => traffic(g, k)?.total || []))),
  );
  const write = (next: Data[], done: string) => store.act(() => store.replace(`api-keys/${family}`, groups, next), done);
  function add(e: SubmitEvent) {
    e.preventDefault();
    const group: Data = { name: form.name.trim(), priority: Number(form.priority) || 0, keys: [{ "api-key": form.key.trim() }] };
    if (form.url.trim()) group["base-url"] = form.url.trim();
    // A compatible endpoint serves only the models listed on it.
    const model = form.model.trim();
    if (compat && model) group.models = [{ name: model, alias: form.alias.trim() || model }];
    write([...groups, group], "Group added.").then((ok) => ok && (form = { ...blank }));
  }
</script>

<div class="head">
  <h1>Providers</h1>
  {#if groups.length}<button class="key quiet" aria-pressed={reveal} onclick={() => (reveal = !reveal)}
      >{reveal ? "Hide keys" : "Show keys"}</button
    >{/if}
  <a class="key" href="#routes">View model routes</a>
</div>

<div class="form">
  <p class="muted">Provider type: <strong>{label(family)}</strong>. OpenAI-compatible is the quick path for most API keys.</p>
  {#if compat}<p class="note" role="note">Active client: <strong>{store.client}</strong>. This provider calls the upstream <code>/chat/completions</code> API. {#if store.client === "Codex CLI"}CliPro accepts Codex CLI's Responses API and translates it to Chat Completions for this provider.{:else}OpenCode uses CliPro's OpenAI-compatible API for this provider.{/if} Use this provider only when its upstream supports Chat Completions; a Responses-only upstream will reject requests.</p>{/if}
  <details>
    <summary>Choose another provider type</summary>
    <label class="field">Provider type<select bind:value={family}>{#each families as f}<option value={f}>{label(f)}</option>{/each}</select></label>
  </details>
</div>

  <Load res={store.config} what="Providers">
    {#snippet children()}
      {#if groups.length}
        <ul class="list groups">
          {#each groups as g, i (i)}
            <li class="stack">
              <div class="section-head">
                <h2>{g.name || `Group ${i + 1}`}</h2>
                {#if g.disabled}<span class="row legend"><span class="lamp off"></span>Disabled</span>{/if}
                {#if compat}<button class="key small" disabled={store.busy} onclick={() => write(groups.map((x, n) => (n === i ? { ...x, disabled: !x.disabled } : x)), g.disabled ? "Group enabled." : "Group disabled.")}
                    >{g.disabled ? "Enable" : "Disable"}</button
                  >{/if}
                <button
                  class="key small quiet danger"
                  disabled={store.busy}
                  onclick={() => confirm(`Delete group ${g.name || i + 1} and its keys?`) && write(groups.filter((_, n) => n !== i), "Group deleted.")}
                  >Delete</button
                >
              </div>
              <p class="legend mono">{g["base-url"] || "Provider default endpoint"} · fallback priority {g.priority ?? 0}</p>
              {#each g.keys || [] as k}
                {@const t = traffic(g, k)}
                <div class="item key-row">
                  <code class="grow ellipsis">{reveal ? k["api-key"] : mask(String(k["api-key"] || ""))}</code>
                  <span class="legend">weight {k.weight ?? 1}</span>
                  {#if t}<Grille data={t} {max} /><span class="num count">{sum(t.total).toLocaleString()}</span>{/if}
                </div>
              {/each}
              {#if g.models?.length}<div class="chips">
                  {#each g.models as m}<span class="chip">CliPro model: {m.alias || m.name} · provider model: {m.name}</span>{/each}
                </div>{/if}
            </li>
          {/each}
        </ul>
      {:else}
        <div class="state">
          <div class="row"><span class="lamp off"></span>No {label(family)} API keys</div>
          <p>Add a provider key and at least one model. Providers with the same CliPro model ID are tried by fallback priority.</p>
        </div>
      {/if}
      {#if usage.error}<p class="note"><span class="lamp {missing(usage.error) ? 'off' : 'bad'}"></span>{missing(usage.error) ? "Per-key traffic is not reported by this server." : text(usage.error)}</p>{/if}
      <form class="form" onsubmit={add}>
        <label class="field">Provider name<input required bind:value={form.name} /></label>
        <label class="field"
          >Base URL<input type="url" required={compat} bind:value={form.url} placeholder={compat ? "https://…/v1" : "Provider default"} /></label
        >
        <label class="field">API key<input type="password" autocomplete="off" required bind:value={form.key} /></label>
        {#if compat}<label class="field">Model<input required pattern={"\\s*\\S.*"} bind:value={form.model} placeholder="Name at the provider" /></label>
          <label class="field">Model ID shown in {store.client}<input bind:value={form.alias} placeholder="Same as provider model" /></label>{/if}
        <button class="key primary" disabled={store.busy}><svg class="i" aria-hidden="true"><use href="#i-plus" /></svg>Add provider</button>
      </form>
    {/snippet}
  </Load>

