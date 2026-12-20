<script lang="ts">
  import { tick } from "svelte";
  import { store } from "../store.svelte";
  import { base, clientModels } from "../api";
  import { readPath, mask, newKey, tools, snippet, clientKey, flag, type Lamp } from "../core";
  import Load from "../Load.svelte";

  const keys = $derived(readPath(store.config.data || {}, "access/api-keys", []) as string[]);
  let pick = $state(0),
    tool = $derived(store.client as (typeof tools)[number]),
    models = $state<string[]>([]),
    model = $state(""),
    test = $state<{ lamp: Lamp; text: string }>({ lamp: "off", text: "" });
  const key = $derived(keys[Math.min(pick, keys.length - 1)] || "");
  const local = ["localhost", "127.0.0.1", "::1"].includes(location.hostname.replace(/^\[|\]$/g, "").toLowerCase());
  const target = $derived(base);
  const blocks = (k: string) => [snippet(tool, target, k || "local", model || "MODEL_ID"), clientKey(k || "local")];
  const needs = $derived(!model);
  const notes: Record<string, string> = {
    "Codex CLI": "Put the first block in ~/.codex/config.toml. If a client key is configured, run the second block in your shell before starting codex.",
    OpenCode: "Put the first block in opencode.json and run the second block in your shell before starting OpenCode.",
  };

  /** Asks this proxy for its model list with the chosen client key, as a tool would. */
  async function check() {
    const k = key;
    test = { lamp: "off", text: "Testing the key…" };
    try {
      const ids = await clientModels(k);
      if (k !== key) return;
      models = ids;
      if (!ids.includes(model)) model = ids[0] || "";
      test = ids.length
        ? { lamp: "ok", text: `Working. This key reaches ${ids.length} model${ids.length > 1 ? "s" : ""}.` }
        : { lamp: "warn", text: "The key works, but no models are available yet. Connect an account first." };
    } catch (e) {
      if (k === key) test = { lamp: "bad", text: e instanceof Error ? e.message : "Cannot reach the proxy." };
    }
  }
  $effect(() => {
    if (key || local) check();
  });
  async function create() {
    if (!(await store.act(() => store.replace("access/api-keys", keys, [...keys, newKey()]), "Client key created."))) return;
    // The button is gone now; continue at the tool choice unless the user already moved on.
    await tick();
    if (document.activeElement === document.body) document.querySelector<HTMLElement>('.seg button[aria-pressed="true"]')?.focus();
  }
</script>

<div class="head"><h1>Quick setup</h1></div>
<p class="muted">
  Choose a model, copy the setup for {tool}, and start using your provider chain.
</p>

<Load res={store.config} what="Client keys">
  {#snippet children()}
    <section class="section">
      <h2>Proxy address</h2>
      <dl class="facts">
        <div><dt>Proxy address</dt><dd class="mono">{base}</dd></div>
        <div><dt>OpenAI-style base URL</dt><dd class="mono">{base}/v1</dd></div>
      </dl>
      {#if local}<p class="note">
          <span class="lamp ok"></span>Local requests need no client key. The generated setup uses a local placeholder accepted only from this machine.
        </p>{/if}
      {#if keys.length || local}
        {#if keys.length > 1 || models.length}<div class="form picks">
            {#if keys.length > 1}<label class="field"
                >Client key<select bind:value={pick}>{#each keys as k, i}<option value={i}>{mask(k)}</option>{/each}</select></label
              >{/if}
            {#if models.length}<label class="field"
                >Model<select bind:value={model}>{#each models as m}<option>{m}</option>{/each}</select></label
              >{/if}
          </div>{/if}
        <div class="row">
          <p class="note grow" role="status"><span class="lamp {test.lamp}" class:live={test.text.endsWith("…")}></span>{test.text}</p>
          <button class="key small" onclick={check}>Test again</button>
        </div>
      {:else}
        <div class="state">
          <div class="row"><span class="lamp warn"></span>No client key yet</div>
          <p>To use this proxy from another machine, create a client key under Advanced → Client keys.</p>
          <button class="key primary" disabled={store.busy} onclick={create}
            ><svg class="i" aria-hidden="true"><use href="#i-plus" /></svg>Create a client key</button
          >
        </div>
      {/if}
    </section>

    {#if keys.length || local}
      <section class="section">
        <h2>Set up a tool</h2>
        <p class="muted">Using <strong>{tool}</strong>. Change this under <a href="#settings">Settings</a>.</p>
        <p class="muted">{notes[tool]}</p>
        {#if tool === "Codex CLI"}<p class="note" role="note">This setup makes Codex CLI use the Responses API with CliPro. For OpenAI-compatible providers, CliPro translates requests to the upstream <code>/chat/completions</code> API. Choose a model whose provider supports Chat Completions.</p>{:else}<p class="note" role="note">This setup makes OpenCode use CliPro's OpenAI-compatible API. OpenAI-compatible providers receive Chat Completions requests from CliPro.</p>{/if}
        {#each blocks(key) as block, i}
          <pre class="code-window" aria-label={`${tool} setup`}><div>{blocks(mask(key))[i]}</div></pre>
          <div class="row">
            <button
              class="key primary"
              disabled={needs}
              onclick={async () => {
                if (await store.act(() => navigator.clipboard.writeText(block), key ? "Copied, with the full key." : "Copied setup.")) flag.set("start-tool", "1");
              }}><svg class="i" aria-hidden="true"><use href="#i-copy" /></svg>Copy</button
            >
            {#if i === blocks(key).length - 1}<span class="legend"
                >{needs
                  ? "Needs a model. Add one to a provider first."
                  : key ? "The copy includes the full key; the page shows it shortened." : "No client key is needed for local use."}</span
              >{/if}
          </div>
        {/each}
      </section>
    {/if}
  {/snippet}
</Load>
