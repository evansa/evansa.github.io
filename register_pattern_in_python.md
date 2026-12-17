<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>The Register Pattern: Adding Objects to Your System Dynamically</title>
<meta name="description" content="A practical guide to the register (registry) pattern: how objects can register themselves dynamically through decorators, subclass hooks and plugin discovery, and the pitfalls to avoid.">
<meta property="og:type" content="article">
<meta property="og:title" content="The Register Pattern: Adding Objects to Your System Dynamically">
<meta property="og:description" content="A practical guide to the register (registry) pattern: how objects can register themselves dynamically through decorators, subclass hooks and plugin discovery, and the pitfalls to avoid.">
<style>
:root {
  --bg: #f6f8fa;
  --surface: #ffffff;
  --ink: #1c2430;
  --muted: #5a6677;
  --rule: #d8dee6;
  --accent: #1d5f8a;
  --code-bg: #eef2f6;
  --code-ink: #1c2430;
  --tok-kw: #7a3e9d;
  --tok-str: #1a7f4b;
  --tok-com: #7b8798;
  --tok-fn: #1d5f8a;
  --tok-num: #b35a00;
  --serif: "Charter", "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif;
  --sans: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  --mono: ui-monospace, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace;
  color-scheme: light;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #12171e;
    --surface: #171d26;
    --ink: #e4e9f0;
    --muted: #9aa6b6;
    --rule: #2a3340;
    --accent: #6cb4e4;
    --code-bg: #0d1218;
    --code-ink: #dbe3ee;
    --tok-kw: #c39be0;
    --tok-str: #7fd3a1;
    --tok-com: #75839a;
    --tok-fn: #7cc0ee;
    --tok-num: #f0a860;
    color-scheme: dark;
  }
}
:root[data-theme="dark"] {
  --bg: #12171e;
  --surface: #171d26;
  --ink: #e4e9f0;
  --muted: #9aa6b6;
  --rule: #2a3340;
  --accent: #6cb4e4;
  --code-bg: #0d1218;
  --code-ink: #dbe3ee;
  --tok-kw: #c39be0;
  --tok-str: #7fd3a1;
  --tok-com: #75839a;
  --tok-fn: #7cc0ee;
  --tok-num: #f0a860;
  color-scheme: dark;
}

*, *::before, *::after { box-sizing: border-box; }
html { -webkit-text-size-adjust: 100%; scroll-padding-top: 1.5rem; }
body {
  margin: 0;
  background: var(--bg);
  color: var(--ink);
  font-family: var(--serif);
  font-size: 1.1875rem;
  line-height: 1.7;
}

.page {
  max-width: 44rem;
  margin: 0 auto;
  padding: 4rem 1.5rem 5rem;
}

header { margin-bottom: 3rem; padding-bottom: 2rem; border-bottom: 1px solid var(--rule); }
h1 {
  font-family: var(--sans);
  font-size: clamp(2rem, 5.2vw, 2.9rem);
  line-height: 1.12;
  letter-spacing: -0.02em;
  font-weight: 750;
  margin: 0 0 1rem;
  text-wrap: balance;
}
.dek {
  font-family: var(--serif);
  font-style: italic;
  font-size: 1.3rem;
  line-height: 1.5;
  color: var(--muted);
  margin: 0;
}

h2, h3 { font-family: var(--sans); line-height: 1.25; letter-spacing: -0.01em; }
h2 { font-size: 1.65rem; font-weight: 700; margin: 3.25rem 0 1rem; }
h3 { font-size: 1.25rem; font-weight: 650; margin: 2.25rem 0 0.75rem; }

p { margin: 0 0 1.25rem; }
ul, ol { margin: 0 0 1.5rem; padding-left: 1.4rem; }
li { margin-bottom: 0.5rem; padding-left: 0.2rem; }
strong { font-weight: 700; }
a { color: var(--accent); }

code {
  font-family: var(--mono);
  font-size: 0.86em;
  background: var(--code-bg);
  padding: 0.12em 0.36em;
  border-radius: 4px;
  overflow-wrap: anywhere;
}

figure.code { margin: 1.75rem 0 2rem; }
figure.code figcaption {
  font-family: var(--sans);
  font-size: 0.85rem;
  color: var(--muted);
  margin-bottom: 0.4rem;
}
pre.hl {
  margin: 0;
  background: var(--code-bg);
  color: var(--code-ink);
  border-left: 3px solid var(--accent);
  border-radius: 0 6px 6px 0;
  padding: 1rem 1.15rem;
  overflow-x: auto;
  font-family: var(--mono);
  font-size: 0.86rem;
  line-height: 1.6;
  tab-size: 4;
}
pre.hl code { background: none; padding: 0; font-size: inherit; overflow-wrap: normal; }
.hl span[class^="k"] { color: var(--tok-kw); }
.hl span[class^="s"] { color: var(--tok-str); }
.hl span[class^="c"] { color: var(--tok-com); font-style: italic; }
.hl span[class^="m"] { color: var(--tok-num); }
.hl .nf, .hl .nc, .hl .nd, .hl .fm { color: var(--tok-fn); }
.hl .nb, .hl .bp { color: var(--tok-num); }

:focus-visible { outline: 2px solid var(--accent); outline-offset: 3px; }

@media (max-width: 520px) {
  body { font-size: 1.0625rem; }
  .page { padding-top: 2.5rem; }
  h2 { font-size: 1.4rem; }
  .dek { font-size: 1.15rem; }
}
@media print {
  body { background: #fff; color: #000; font-size: 11pt; }
  .page { max-width: none; padding: 0; }
  pre.hl { white-space: pre-wrap; border: 1px solid #ccc; }
}
</style>
</head>
<body>
<main class="page">
<article>
<header>
<h1>The Register Pattern: Adding Objects to Your System Dynamically</h1>
<p class="dek">How a small lookup table can make your code open to extension without ever editing the core.</p>
</header>

<p>Every growing codebase eventually meets the same problem. You start with a handful of exporters, parsers, payment providers or commands, and a tidy <code>if/elif</code> chain picks the right one. Then a fifth arrives, then a tenth, and every new addition means reopening the same function and hoping you don’t break the others.</p>

<p>The <strong>register pattern</strong> (often called the <strong>registry pattern</strong>) is a simple way out. Instead of the core code knowing about every implementation, implementations announce themselves to a central registry, and the core code simply looks them up. In this article we’ll look at what the pattern is, how objects can be registered dynamically, and where it can go wrong.</p>

<h2 id="what-is-it">What is the register pattern?</h2>

<p>At its heart, a registry is a shared mapping from a <strong>key</strong> to an <strong>object</strong>: usually a class, a factory function or a ready-made instance. It has two responsibilities:</p>

<ol>
<li><strong>Registration:</strong> letting objects add themselves under a name.</li>
<li><strong>Lookup:</strong> handing the right object back when someone asks for it by name.</li>
</ol>

<p>The core code depends only on the registry, never on the concrete implementations. That gives you the <strong>open/closed principle</strong> in practice: the system is open to extension (add a new implementation) but closed to modification (no existing code changes).</p>

<p>Here is the simplest possible version in Python:</p>

<figure class="code"><figcaption>A minimal registry</figcaption><pre class="hl"><code><span class="k">class</span><span class="w"> </span><span class="nc">Registry</span><span class="p">:</span>
    <span class="k">def</span><span class="w"> </span><span class="fm">__init__</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">_items</span> <span class="o">=</span> <span class="p">{}</span>

    <span class="k">def</span><span class="w"> </span><span class="nf">register</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">name</span><span class="p">,</span> <span class="n">obj</span><span class="p">):</span>
        <span class="k">if</span> <span class="n">name</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">_items</span><span class="p">:</span>
            <span class="k">raise</span> <span class="ne">ValueError</span><span class="p">(</span><span class="sa">f</span><span class="s2">"</span><span class="si">{</span><span class="n">name</span><span class="si">!r}</span><span class="s2"> is already registered"</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">_items</span><span class="p">[</span><span class="n">name</span><span class="p">]</span> <span class="o">=</span> <span class="n">obj</span>

    <span class="k">def</span><span class="w"> </span><span class="nf">get</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">name</span><span class="p">):</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="k">return</span> <span class="bp">self</span><span class="o">.</span><span class="n">_items</span><span class="p">[</span><span class="n">name</span><span class="p">]</span>
        <span class="k">except</span> <span class="ne">KeyError</span><span class="p">:</span>
            <span class="k">raise</span> <span class="ne">KeyError</span><span class="p">(</span><span class="sa">f</span><span class="s2">"No object registered as </span><span class="si">{</span><span class="n">name</span><span class="si">!r}</span><span class="s2">"</span><span class="p">)</span> <span class="kn">from</span><span class="w"> </span><span class="kc">None</span>

    <span class="k">def</span><span class="w"> </span><span class="nf">names</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="k">return</span> <span class="nb">sorted</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">_items</span><span class="p">)</span></code></pre></figure>

<p>That is the whole idea. Everything else is about <em>how</em> and <em>when</em> objects get into that dictionary.</p>

<h2 id="problem">A concrete problem</h2>

<p>Imagine a tool that exports reports in different formats. The naive approach looks like this:</p>

<figure class="code"><figcaption>Selecting an exporter with if/elif</figcaption><pre class="hl"><code><span class="k">def</span><span class="w"> </span><span class="nf">export</span><span class="p">(</span><span class="n">report</span><span class="p">,</span> <span class="n">fmt</span><span class="p">):</span>
    <span class="k">if</span> <span class="n">fmt</span> <span class="o">==</span> <span class="s2">"json"</span><span class="p">:</span>
        <span class="k">return</span> <span class="n">JsonExporter</span><span class="p">()</span><span class="o">.</span><span class="n">export</span><span class="p">(</span><span class="n">report</span><span class="p">)</span>
    <span class="k">elif</span> <span class="n">fmt</span> <span class="o">==</span> <span class="s2">"csv"</span><span class="p">:</span>
        <span class="k">return</span> <span class="n">CsvExporter</span><span class="p">()</span><span class="o">.</span><span class="n">export</span><span class="p">(</span><span class="n">report</span><span class="p">)</span>
    <span class="k">elif</span> <span class="n">fmt</span> <span class="o">==</span> <span class="s2">"xml"</span><span class="p">:</span>
        <span class="k">return</span> <span class="n">XmlExporter</span><span class="p">()</span><span class="o">.</span><span class="n">export</span><span class="p">(</span><span class="n">report</span><span class="p">)</span>
    <span class="k">raise</span> <span class="ne">ValueError</span><span class="p">(</span><span class="n">fmt</span><span class="p">)</span></code></pre></figure>

<p>Every new format forces an edit to <code>export</code>. With a registry, that function becomes permanent:</p>

<figure class="code"><figcaption>The same function, backed by a registry</figcaption><pre class="hl"><code><span class="n">exporters</span> <span class="o">=</span> <span class="n">Registry</span><span class="p">()</span>

<span class="k">def</span><span class="w"> </span><span class="nf">export</span><span class="p">(</span><span class="n">report</span><span class="p">,</span> <span class="n">fmt</span><span class="p">):</span>
    <span class="n">exporter_cls</span> <span class="o">=</span> <span class="n">exporters</span><span class="o">.</span><span class="n">get</span><span class="p">(</span><span class="n">fmt</span><span class="p">)</span>
    <span class="k">return</span> <span class="n">exporter_cls</span><span class="p">()</span><span class="o">.</span><span class="n">export</span><span class="p">(</span><span class="n">report</span><span class="p">)</span></code></pre></figure>

<p>Now the question is how <code>JsonExporter</code>, <code>CsvExporter</code> and friends get into <code>exporters</code>.</p>

<h2 id="four-ways">Four ways to register objects dynamically</h2>

<h3 id="manual">1. Manual registration</h3>

<p>The most explicit approach is to call <code>register</code> yourself, typically at startup:</p>

<figure class="code"><figcaption>Registering at startup</figcaption><pre class="hl"><code><span class="n">exporters</span><span class="o">.</span><span class="n">register</span><span class="p">(</span><span class="s2">"json"</span><span class="p">,</span> <span class="n">JsonExporter</span><span class="p">)</span>
<span class="n">exporters</span><span class="o">.</span><span class="n">register</span><span class="p">(</span><span class="s2">"csv"</span><span class="p">,</span> <span class="n">CsvExporter</span><span class="p">)</span></code></pre></figure>

<p>It’s easy to read and easy to debug, but you’ve moved the list of implementations rather than removed it. Someone still has to remember to add a line. It works well for small systems, and it is the right baseline to compare the others against.</p>

<h3 id="decorator">2. Decorator-based registration</h3>

<p>A decorator lets each class register itself at the point where it is defined, so the registration can’t drift away from the class:</p>

<figure class="code"><figcaption>A registering decorator</figcaption><pre class="hl"><code><span class="k">class</span><span class="w"> </span><span class="nc">Registry</span><span class="p">:</span>
    <span class="c1"># ...as before...</span>

    <span class="k">def</span><span class="w"> </span><span class="nf">decorator</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">name</span><span class="p">):</span>
        <span class="k">def</span><span class="w"> </span><span class="nf">wrap</span><span class="p">(</span><span class="n">obj</span><span class="p">):</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">register</span><span class="p">(</span><span class="n">name</span><span class="p">,</span> <span class="n">obj</span><span class="p">)</span>
            <span class="k">return</span> <span class="n">obj</span>  <span class="c1"># return the object unchanged</span>
        <span class="k">return</span> <span class="n">wrap</span>

<span class="n">exporters</span> <span class="o">=</span> <span class="n">Registry</span><span class="p">()</span>

<span class="nd">@exporters</span><span class="o">.</span><span class="n">decorator</span><span class="p">(</span><span class="s2">"json"</span><span class="p">)</span>
<span class="k">class</span><span class="w"> </span><span class="nc">JsonExporter</span><span class="p">:</span>
    <span class="k">def</span><span class="w"> </span><span class="nf">export</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">report</span><span class="p">):</span>
        <span class="o">...</span>

<span class="nd">@exporters</span><span class="o">.</span><span class="n">decorator</span><span class="p">(</span><span class="s2">"csv"</span><span class="p">)</span>
<span class="k">class</span><span class="w"> </span><span class="nc">CsvExporter</span><span class="p">:</span>
    <span class="k">def</span><span class="w"> </span><span class="nf">export</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">report</span><span class="p">):</span>
        <span class="o">...</span></code></pre></figure>

<p>This is the most popular style in Python, and you’ll recognise it from web frameworks that use <code>@app.route("/path")</code> to register handlers. The decorator returns the original class untouched, so nothing else about it changes. The registration is a side effect that happens when the module is imported.</p>

<h3 id="subclass">3. Automatic registration through subclassing</h3>

<p>If your implementations share a base class, you can skip the decorator entirely. Python calls <code>__init_subclass__</code> every time a subclass is defined, which makes it a natural hook:</p>

<figure class="code"><figcaption>Registration through __init_subclass__</figcaption><pre class="hl"><code><span class="k">class</span><span class="w"> </span><span class="nc">Exporter</span><span class="p">:</span>
    <span class="n">registry</span> <span class="o">=</span> <span class="p">{}</span>

    <span class="k">def</span><span class="w"> </span><span class="nf">__init_subclass__</span><span class="p">(</span><span class="bp">cls</span><span class="p">,</span> <span class="o">/</span><span class="p">,</span> <span class="n">name</span><span class="o">=</span><span class="kc">None</span><span class="p">,</span> <span class="o">**</span><span class="n">kwargs</span><span class="p">):</span>
        <span class="nb">super</span><span class="p">()</span><span class="o">.</span><span class="n">__init_subclass__</span><span class="p">(</span><span class="o">**</span><span class="n">kwargs</span><span class="p">)</span>
        <span class="n">key</span> <span class="o">=</span> <span class="n">name</span> <span class="ow">or</span> <span class="bp">cls</span><span class="o">.</span><span class="vm">__name__</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span>
        <span class="k">if</span> <span class="n">key</span> <span class="ow">in</span> <span class="n">Exporter</span><span class="o">.</span><span class="n">registry</span><span class="p">:</span>
            <span class="k">raise</span> <span class="ne">ValueError</span><span class="p">(</span><span class="sa">f</span><span class="s2">"</span><span class="si">{</span><span class="n">key</span><span class="si">!r}</span><span class="s2"> is already registered"</span><span class="p">)</span>
        <span class="n">Exporter</span><span class="o">.</span><span class="n">registry</span><span class="p">[</span><span class="n">key</span><span class="p">]</span> <span class="o">=</span> <span class="bp">cls</span>

    <span class="k">def</span><span class="w"> </span><span class="nf">export</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">report</span><span class="p">):</span>
        <span class="k">raise</span> <span class="ne">NotImplementedError</span>

<span class="k">class</span><span class="w"> </span><span class="nc">JsonExporter</span><span class="p">(</span><span class="n">Exporter</span><span class="p">,</span> <span class="n">name</span><span class="o">=</span><span class="s2">"json"</span><span class="p">):</span>
    <span class="k">def</span><span class="w"> </span><span class="nf">export</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">report</span><span class="p">):</span>
        <span class="o">...</span>

<span class="k">class</span><span class="w"> </span><span class="nc">CsvExporter</span><span class="p">(</span><span class="n">Exporter</span><span class="p">,</span> <span class="n">name</span><span class="o">=</span><span class="s2">"csv"</span><span class="p">):</span>
    <span class="k">def</span><span class="w"> </span><span class="nf">export</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">report</span><span class="p">):</span>
        <span class="o">...</span></code></pre></figure>

<p>Defining the subclass <em>is</em> the registration. There’s nothing to forget, which makes this approach well suited to plugin-style architectures. Before <code>__init_subclass__</code> existed (Python 3.6), the same effect required a metaclass, and you will still see that in older code.</p>

<h3 id="discovery">4. Discovery of plugins at runtime</h3>

<p>So far every implementation has lived in code you control. The most dynamic form of registration finds implementations you have never seen. There are two common techniques.</p>

<p><strong>Scanning a package.</strong> Import every module in a directory so that their decorators or subclass hooks fire:</p>

<figure class="code"><figcaption>Importing every module in a package</figcaption><pre class="hl"><code><span class="kn">import</span><span class="w"> </span><span class="nn">importlib</span>
<span class="kn">import</span><span class="w"> </span><span class="nn">pkgutil</span>

<span class="kn">import</span><span class="w"> </span><span class="nn">myapp.exporters</span><span class="w"> </span><span class="k">as</span><span class="w"> </span><span class="nn">exporters_pkg</span>

<span class="k">def</span><span class="w"> </span><span class="nf">load_builtin_exporters</span><span class="p">():</span>
    <span class="k">for</span> <span class="n">module</span> <span class="ow">in</span> <span class="n">pkgutil</span><span class="o">.</span><span class="n">iter_modules</span><span class="p">(</span><span class="n">exporters_pkg</span><span class="o">.</span><span class="n">__path__</span><span class="p">):</span>
        <span class="n">importlib</span><span class="o">.</span><span class="n">import_module</span><span class="p">(</span><span class="sa">f</span><span class="s2">"</span><span class="si">{</span><span class="n">exporters_pkg</span><span class="o">.</span><span class="vm">__name__</span><span class="si">}</span><span class="s2">.</span><span class="si">{</span><span class="n">module</span><span class="o">.</span><span class="n">name</span><span class="si">}</span><span class="s2">"</span><span class="p">)</span></code></pre></figure>

<p>Drop a new file into the <code>exporters</code> package and it is picked up automatically.</p>

<p><strong>Entry points.</strong> For third-party plugins installed as separate packages, Python’s packaging metadata offers entry points. A plugin declares itself in its <code>pyproject.toml</code>:</p>

<figure class="code"><figcaption>pyproject.toml of the plugin</figcaption><pre class="hl"><code><span class="k">[project.entry-points.</span><span class="s2">"myapp.exporters"</span><span class="k">]</span>
<span class="n">yaml</span><span class="w"> </span><span class="o">=</span><span class="w"> </span><span class="s2">"myapp_yaml.exporter:YamlExporter"</span></code></pre></figure>

<p>and the host application discovers it without knowing the package exists:</p>

<figure class="code"><figcaption>Loading plugins in the host application</figcaption><pre class="hl"><code><span class="kn">from</span><span class="w"> </span><span class="nn">importlib.metadata</span><span class="w"> </span><span class="kn">import</span> <span class="n">entry_points</span>

<span class="k">for</span> <span class="n">ep</span> <span class="ow">in</span> <span class="n">entry_points</span><span class="p">(</span><span class="n">group</span><span class="o">=</span><span class="s2">"myapp.exporters"</span><span class="p">):</span>
    <span class="n">exporters</span><span class="o">.</span><span class="n">register</span><span class="p">(</span><span class="n">ep</span><span class="o">.</span><span class="n">name</span><span class="p">,</span> <span class="n">ep</span><span class="o">.</span><span class="n">load</span><span class="p">())</span></code></pre></figure>

<p>Now anyone can <code>pip install myapp-yaml</code> and gain a new export format with zero changes to your application. This is how tools such as pytest and many command-line frameworks support plugins.</p>

<h2 id="more-than-classes">Registering more than classes</h2>

<p>A registry can hold whatever suits your design:</p>

<ul>
<li><strong>Classes</strong>, instantiated on demand, as above.</li>
<li><strong>Factory functions</strong>, useful when construction needs arguments or configuration.</li>
<li><strong>Instances</strong>, for stateless singletons such as validators or middleware.</li>
<li><strong>Plain functions</strong>, as in command handlers or event listeners.</li>
</ul>

<p>Storing classes or factories rather than instances usually gives you more flexibility, because the caller decides when (and how often) to construct them.</p>

<h2 id="pitfalls">Pitfalls to watch for</h2>

<p>The register pattern is powerful, but its convenience hides some traps.</p>

<p><strong>Registration depends on imports.</strong> With decorators and subclass hooks, a class is only registered if its module has actually been imported. If nothing imports <code>csv_exporter.py</code>, the <code>"csv"</code> format silently doesn’t exist. Make loading explicit, for example with a single <code>load_plugins()</code> call at startup, rather than relying on accidental imports.</p>

<p><strong>Name collisions.</strong> Two modules registering the same key should fail loudly, as our <code>register</code> method does, instead of one silently overwriting the other. If overriding is a feature, make it an explicit option.</p>

<p><strong>Global state.</strong> A module-level registry is effectively a global variable. It makes tests leak into each other and makes behaviour depend on import order. Give your registry a way to be reset or copied in tests, or pass registries explicitly where practical.</p>

<p><strong>Poor error messages.</strong> When a lookup fails, say what <em>is</em> available. <code>No exporter 'xlm'. Available: csv, json, xml</code> is far more helpful than a bare <code>KeyError</code>.</p>

<p><strong>Thread safety.</strong> Most registries are filled once at startup and read many times afterwards, which is safe. If you register at runtime from multiple threads, guard writes with a lock.</p>

<p><strong>Hidden control flow.</strong> Because registration is a side effect, newcomers may struggle to see where things come from. Good naming, documentation and a way to list registered items (<code>registry.names()</code>) go a long way.</p>

<h2 id="when">When to use it, and when not to</h2>

<p>Reach for a registry when you have a <strong>family of interchangeable implementations</strong> chosen by a name or type at runtime, and when you expect that family to grow, especially if others will contribute to it. Parsers, serializers, database backends, CLI commands, authentication providers and test fixtures are classic fits.</p>

<p>Skip it when you have two or three implementations that rarely change. A plain <code>dict</code> or even an <code>if</code> statement is clearer, and indirection has a cost. A pattern that saves you from editing one function but makes the whole system harder to follow is not a good trade.</p>

<h2 id="conclusion">Conclusion</h2>

<p>The register pattern boils down to one small idea: let implementations announce themselves instead of making the core hunt for them. Whether you register by hand, with a decorator, through <code>__init_subclass__</code> or via runtime plugin discovery, the payoff is the same. New behaviour can be added without touching the code that uses it.</p>

<p>Start with the simplest approach that works, make registration explicit and loud when it goes wrong, and let the registry grow only as fast as your needs do.</p>

</article>
</main>
</body>
</html>
