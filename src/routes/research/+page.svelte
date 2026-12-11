<script>
	import * as m from '$lib/paraglide/messages.js';
	import { reveal } from '$lib/actions/reveal.js';
	import { links } from '$lib/config/links.js';
	import Seo from '$lib/components/Seo.svelte';
	import PageHeader from '$lib/components/PageHeader.svelte';
	import Icon from '$lib/components/Icon.svelte';
	import cowcatcherLogo from '$lib/assets/CowCatchterAI logo.svg';
	import calvingcatcherLogo from '$lib/assets/calvingcatcherAI logo.svg';

	const mailto = `mailto:${links.email}?subject=${encodeURIComponent('Research / onderzoek – CowCatcher AI')}`;

	const kit = [
		{ open: true, label: m.research_kit_software },
		{ open: true, label: m.research_kit_models },
		{ open: true, label: m.research_kit_scripts },
		{ open: true, label: m.research_kit_annotation },
		{ open: false, label: m.research_kit_datasets }
	];

	const help = [
		{ icon: 'unlock', title: m.research_help_free_title, text: m.research_help_free_text },
		{ icon: 'code', title: m.research_help_scripts_title, text: m.research_help_scripts_text },
		{ icon: 'tag', title: m.research_help_annotation_title, text: m.research_help_annotation_text },
		{ icon: 'camera', title: m.research_help_setup_title, text: m.research_help_setup_text },
		{ icon: 'download', title: m.research_help_data_title, text: m.research_help_data_text },
		{ icon: 'check-circle', title: m.research_help_compare_title, text: m.research_help_compare_text }
	];

	const models = [
		{
			name: 'CalvingCatcher',
			logo: calvingcatcherLogo,
			tag: m.research_model_calving_tag,
			text: m.research_model_calving_text,
			stats: [
				{ value: '18,258', label: m.research_model_calving_stat1 },
				{ value: '94.8%', label: m.research_model_calving_stat2 }
			],
			hf: 'https://huggingface.co/CowcatcherAI/Calvingcatcher',
			github: 'https://github.com/CowCatcherAI/CalvingCatcherAI'
		},
		{
			name: 'CowCatcher',
			logo: cowcatcherLogo,
			tag: m.research_model_cow_tag,
			text: m.research_model_cow_text,
			stats: [
				{ value: '99.8%', label: m.research_model_cow_stat1 },
				{ value: '0', label: m.research_model_cow_stat2 }
			],
			hf: 'https://huggingface.co/CowcatcherAI/Cowcatcher',
			github: links.github
		}
	];

	const extra = [
		{ icon: 'search', title: m.research_extra_tail_title, text: m.research_extra_tail_text },
		{ icon: 'camera', title: m.research_extra_source_title, text: m.research_extra_source_text },
		{ icon: 'wrench', title: m.research_extra_adapt_title, text: m.research_extra_adapt_text }
	];

	/*
	 * Een echt metadatabestand van de AI Detector: een afkalving op 6 december
	 * 2026 waarbij de poten werden gezien (map detections/calvings/unvalidated).
	 * De nummers verwijzen naar de uitleg onder het codeblok.
	 */
	const metaLines = [
		{ key: 'timestamp', value: '"2026-12-06T15-38-47.497509"' },
		{ key: 'event_id', value: '"f6fb5349a22a400fa5bb07c61b370a15"' },
		{ key: 'camera', value: '"75a69b2069f3"' },
		{ key: 'validated', value: 'null', note: 1 },
		{ key: 'confidence', value: '0.7744140625', note: 2 },
		{ key: 'confidences', value: '{ "legs": 0.7744140625 }', note: 2 },
		{ key: 'detections', value: '393', note: 3 },
		{ key: 'start', value: '"2026-12-06T15:37:53.506168"', note: 4 },
		{ key: 'end', value: '"2026-12-06T15:38:53.930872"', note: 4 },
		{ key: 'duration', value: '60.424704', note: 5 },
		{ key: 'crop', value: '{ "x1": 582, "y1": 218, "x2": 604, "y2": 243 }' },
		{ key: 'validation_error', value: 'null', last: true }
	];

	const metaNotes = [
		m.research_meta_note_review,
		m.research_meta_note_confidence,
		m.research_meta_note_frames,
		m.research_meta_note_time,
		m.research_meta_note_duration
	];
</script>

<Seo title={m.research_seo_title()} description={m.research_lead()} />

<PageHeader eyebrow={m.research_eyebrow()} title={m.research_title()} lead={m.research_lead()}>
	{#snippet actions()}
		<a href={mailto} class="btn btn--solid btn--lg">
			<Icon name="mail" size={18} />
			{m.research_btn_email()}
			<span class="btn__icon"><Icon name="arrow-right" /></span>
		</a>
		<a href="https://huggingface.co/CowcatcherAI" target="_blank" rel="noopener noreferrer" class="btn btn--ghost btn--lg">
			{m.research_btn_models()}
			<Icon name="arrow-up-right" size={16} />
		</a>
	{/snippet}

	{#snippet aside()}
		<div class="kit">
			<div class="kit-head">
				<span class="kit-icon"><Icon name="flask" size={22} /></span>
				<span class="kit-title">{m.research_kit_title()}</span>
			</div>
			<ul class="kit-list">
				{#each kit as item}
					<li class:closed={!item.open}>
						<span class="kit-mark"><Icon name={item.open ? 'check' : 'lock'} size={15} stroke={2} /></span>
						<span>{item.label()}</span>
					</li>
				{/each}
			</ul>
			<a class="kit-mail" href={mailto}>
				<Icon name="mail" size={16} />
				{links.email}
			</a>
		</div>
	{/snippet}
</PageHeader>

<!-- Waar we bij helpen -->
<section class="section help">
	<div class="container">
		<div class="section-head section-head--split" use:reveal>
			<span class="eyebrow">{m.research_help_eyebrow()}</span>
			<h2 class="h-section">{m.research_help_title()}</h2>
			<p class="lead">{m.research_help_lead()}</p>
		</div>

		<ol class="help-grid" use:reveal={{ stagger: 80 }}>
			{#each help as item, i}
				<li class="help-item">
					<div class="help-top">
						<span class="num">0{i + 1}</span>
						<span class="icon"><Icon name={item.icon} size={20} /></span>
					</div>
					<h3>{item.title()}</h3>
					<p>{item.text()}</p>
				</li>
			{/each}
		</ol>
	</div>
</section>

<!-- Meer dan de boer nodig heeft: onderzoek op maat en metadata -->
<section class="extra-section">
	<div class="container">
		<div class="extra" use:reveal>
			<div class="extra-copy">
				<span class="eyebrow eyebrow--dark">{m.research_extra_eyebrow()}</span>
				<h2 class="extra-title">{m.research_extra_title()}</h2>
				<p class="extra-lead">{m.research_extra_lead()}</p>

				<ul class="extra-list">
					{#each extra as item}
						<li>
							<span class="extra-icon"><Icon name={item.icon} size={20} /></span>
							<div>
								<h3>{item.title()}</h3>
								<p>{item.text()}</p>
							</div>
						</li>
					{/each}
				</ul>
			</div>

			<figure class="meta">
				<div class="meta-window">
					<div class="meta-bar">
						<span class="meta-dots" aria-hidden="true"><i></i><i></i><i></i></span>
						<span class="meta-file">metadata.json</span>
						<span class="meta-badge">{m.research_meta_example()}</span>
					</div>
					<pre class="meta-code"><code><span class="p">{'{'}</span>
{#each metaLines as line}<span class="line" class:marked={line.note}>  <span class="k">"{line.key}"</span><span class="p">: </span><span class="v">{line.value}</span><span class="p">{line.last ? '' : ','}</span>{#if line.note}<span class="pin">{line.note}</span>{/if}</span>
{/each}<span class="p">{'}'}</span></code></pre>
				</div>
				<figcaption>
					<p class="meta-caption">{m.research_meta_caption()}</p>
					<ol class="meta-notes">
						{#each metaNotes as note, i}
							<li><span class="pin">{i + 1}</span>{note()}</li>
						{/each}
					</ol>
				</figcaption>
			</figure>
		</div>
	</div>
</section>

<!-- De modellen -->
<section class="section models-section">
	<div class="container">
		<div class="section-head" use:reveal>
			<span class="eyebrow">{m.research_models_eyebrow()}</span>
			<h2 class="h-section">{m.research_models_title()}</h2>
			<p class="lead">{m.research_models_lead()}</p>
		</div>

		<div class="models" use:reveal={{ stagger: 120 }}>
			{#each models as model (model.name)}
				<article class="model bezel">
					<div class="bezel__inner model-inner">
						<header class="model-head">
							<img src={model.logo} alt="" class="model-logo" />
							<div>
								<span class="chip">{model.tag()}</span>
								<h3>{model.name}</h3>
							</div>
						</header>
						<p class="model-text">{model.text()}</p>
						<dl class="stats">
							{#each model.stats as stat}
								<div class="stat">
									<dt>{stat.label()}</dt>
									<dd>{stat.value}</dd>
								</div>
							{/each}
						</dl>
						<div class="model-links">
							<a href={model.hf} target="_blank" rel="noopener noreferrer" class="btn btn--ink">
								{m.research_model_hf()}
								<span class="btn__icon btn__icon--up"><Icon name="arrow-up-right" /></span>
							</a>
							<a href={model.github} target="_blank" rel="noopener noreferrer" class="btn btn--ghost">
								<Icon name="github" size={16} />
								{m.research_model_github()}
							</a>
						</div>
					</div>
				</article>
			{/each}
		</div>

		<p class="license" use:reveal>
			<Icon name="book" size={18} />
			<span>{m.research_license_note()}</span>
		</p>

		<aside class="private" use:reveal>
			<span class="private-icon"><Icon name="lock" size={26} /></span>
			<div>
				<h3>{m.research_data_title()}</h3>
				<p>{m.research_data_text()}</p>
			</div>
		</aside>
	</div>
</section>

<!-- Contact -->
<section class="cta-section">
	<div class="container">
		<div class="cta" use:reveal>
			<div class="cta-copy">
				<span class="eyebrow eyebrow--dark">{m.research_eyebrow()}</span>
				<h2 class="cta-title">{m.research_cta_title()}</h2>
				<p class="cta-text">{m.research_cta_text()}</p>
			</div>
			<div class="btn-row">
				<a href={mailto} class="btn btn--amber btn--lg">
					<Icon name="mail" size={18} />
					{links.email}
					<span class="btn__icon"><Icon name="arrow-right" /></span>
				</a>
				<a href={links.telegram} target="_blank" rel="noopener noreferrer" class="btn btn--ghost-dark btn--lg">
					<Icon name="telegram" size={18} />
					{m.research_cta_telegram()}
				</a>
				<a href={links.github} target="_blank" rel="noopener noreferrer" class="btn btn--ghost-dark btn--lg">
					<Icon name="github" size={18} /> GitHub
				</a>
			</div>
		</div>
	</div>
</section>

<style>
	/* Kaarttitels in de koppenletter, net als op de pagina Over ons */
	.help-item h3,
	.model-head h3,
	.private h3 {
		font-family: var(--font-heading);
		font-weight: 400;
		line-height: 0.95;
		letter-spacing: 0.01em;
		text-transform: uppercase;
	}

	/* ── Kaart rechts in de kop: wat is open ── */
	.kit {
		display: grid;
		gap: 1.25rem;
		padding: clamp(1.5rem, 3.5vw, 2.25rem);
		border-radius: var(--radius-xl);
		background:
			radial-gradient(26rem 16rem at 0% 0%, oklch(40% 0.08 150 / 0.75), transparent 70%),
			var(--forest);
		box-shadow: var(--shadow-lg);
		color: var(--on-dark);
		transform: rotate(-1.2deg);
	}

	.kit-head {
		display: flex;
		align-items: center;
		gap: 0.85rem;
	}

	.kit-icon {
		display: grid;
		place-items: center;
		width: 2.75rem;
		height: 2.75rem;
		border-radius: var(--radius-sm);
		background: var(--accent-amber);
		color: var(--forest);
	}

	.kit-title {
		font-family: var(--font-heading);
		font-size: clamp(2rem, 3.6vw, 2.6rem);
		line-height: 1;
	}

	.kit-list {
		display: grid;
		gap: 0.7rem;
		margin: 0;
		padding: 0;
		list-style: none;
	}

	.kit-list li {
		display: flex;
		align-items: flex-start;
		gap: 0.7rem;
		font-size: 0.98rem;
		line-height: 1.45;
	}

	.kit-mark {
		display: grid;
		place-items: center;
		flex-shrink: 0;
		width: 1.5rem;
		height: 1.5rem;
		border-radius: 50%;
		background: oklch(100% 0 0 / 0.12);
		color: var(--accent-amber);
	}

	.kit-list li.closed {
		color: var(--on-dark-muted);
	}

	.kit-list li.closed .kit-mark {
		background: transparent;
		box-shadow: inset 0 0 0 1px var(--line-dark);
		color: var(--on-dark-muted);
	}

	.kit-mail {
		display: inline-flex;
		align-items: center;
		gap: 0.55rem;
		width: fit-content;
		padding-top: 1rem;
		border-top: 1px solid var(--line-dark);
		color: var(--on-dark);
		font-weight: 500;
		text-decoration: none;
		overflow-wrap: anywhere;
	}

	.kit-mail:hover {
		color: var(--accent-amber);
	}

	/* ── Waar we bij helpen ── */
	.help {
		padding-top: 1rem;
		padding-bottom: calc(var(--section-y) * 0.6);
	}

	.help-grid {
		display: grid;
		gap: 1px;
		margin: 0;
		padding: 0;
		list-style: none;
		border-radius: var(--radius-xl);
		overflow: hidden;
		background: var(--line);
		box-shadow: 0 0 0 1px var(--line);
	}

	.help-item {
		display: grid;
		gap: 0.9rem;
		align-content: start;
		padding: clamp(1.5rem, 3.5vw, 2.5rem);
		background: var(--card-bg);
		transition: background-color var(--dur) var(--ease-out);
	}

	.help-item:hover {
		background: oklch(99.4% 0.006 145);
	}

	.help-top {
		display: flex;
		align-items: center;
		justify-content: space-between;
	}

	.num {
		font-family: var(--font-heading);
		font-size: 2.6rem;
		line-height: 0.85;
		color: var(--accent-amber);
	}

	.icon {
		display: grid;
		place-items: center;
		width: 2.6rem;
		height: 2.6rem;
		border-radius: var(--radius-sm);
		background: var(--primary-soft);
		color: var(--primary);
	}

	.help-item h3 {
		font-size: clamp(1.7rem, 2.8vw, 2.1rem);
	}

	.help-item p {
		color: var(--text-muted);
	}

	@media (min-width: 800px) {
		.help-grid {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
	}

	@media (min-width: 1100px) {
		.help-grid {
			grid-template-columns: repeat(3, minmax(0, 1fr));
		}
	}

	/* ── Onderzoek op maat + metadata ── */
	.extra-section {
		padding-bottom: calc(var(--section-y) * 0.6);
	}

	.extra {
		display: grid;
		gap: clamp(2rem, 4vw, 3.5rem);
		padding: clamp(1.75rem, 4vw, 3.5rem);
		border-radius: var(--radius-xl);
		background:
			radial-gradient(40rem 26rem at 0% 0%, oklch(40% 0.08 150 / 0.7), transparent 70%),
			radial-gradient(30rem 20rem at 100% 100%, oklch(45% 0.1 80 / 0.25), transparent 70%),
			var(--forest);
		color: var(--on-dark);
		box-shadow: var(--shadow-lg);
	}

	@media (min-width: 1000px) {
		.extra {
			grid-template-columns: minmax(0, 1fr) minmax(0, 1.05fr);
			align-items: start;
		}
	}

	.extra-copy {
		display: grid;
		gap: 1.25rem;
		justify-items: start;
	}

	.extra-title {
		font-size: clamp(2.4rem, 5vw, 3.8rem);
		line-height: 0.95;
		color: var(--on-dark);
	}

	.extra-lead {
		font-size: clamp(1.02rem, 1.5vw, 1.15rem);
		line-height: 1.6;
		color: var(--on-dark-muted);
	}

	.extra-list {
		display: grid;
		gap: 1.1rem;
		margin: 0.5rem 0 0;
		padding: 0;
		list-style: none;
	}

	.extra-list li {
		display: flex;
		gap: 1rem;
		align-items: flex-start;
	}

	.extra-icon {
		display: grid;
		place-items: center;
		flex-shrink: 0;
		width: 2.6rem;
		height: 2.6rem;
		border-radius: var(--radius-sm);
		background: oklch(100% 0 0 / 0.08);
		box-shadow: inset 0 0 0 1px var(--line-dark);
		color: var(--accent-amber);
	}

	.extra-list h3 {
		font-size: 1.05rem;
		color: var(--on-dark);
		margin-bottom: 0.2rem;
	}

	.extra-list p {
		font-size: 0.95rem;
		line-height: 1.55;
		color: var(--on-dark-muted);
	}

	.meta {
		display: grid;
		gap: 1.25rem;
		margin: 0;
		min-width: 0;
	}

	.meta-window {
		border-radius: var(--radius-lg);
		background: oklch(17% 0.025 150);
		box-shadow:
			inset 0 0 0 1px var(--line-dark),
			0 24px 48px -20px oklch(0% 0 0 / 0.5);
		overflow: hidden;
	}

	.meta-bar {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		padding: 0.75rem 1rem;
		border-bottom: 1px solid var(--line-dark);
	}

	.meta-dots {
		display: inline-flex;
		gap: 0.35rem;
	}

	.meta-dots i {
		width: 0.6rem;
		height: 0.6rem;
		border-radius: 50%;
		background: oklch(100% 0 0 / 0.18);
	}

	.meta-file {
		font-family: var(--font-mono);
		font-size: 0.8rem;
		color: var(--on-dark-muted);
	}

	.meta-badge {
		margin-left: auto;
		padding: 0.15rem 0.55rem;
		border-radius: var(--radius-pill);
		background: oklch(65% 0.16 75 / 0.18);
		color: var(--accent-amber);
		font-size: 0.68rem;
		font-weight: 600;
		letter-spacing: 0.1em;
		text-transform: uppercase;
	}

	.meta-code {
		margin: 0;
		padding: 1.1rem 1.1rem 1.25rem;
		overflow-x: auto;
		font-family: var(--font-mono);
		font-size: 0.8rem;
		line-height: 1.85;
		color: var(--on-dark-muted);
		background: none;
	}

	.meta-code code {
		font: inherit;
		background: none;
		padding: 0;
	}

	.meta-code .line {
		display: inline-block;
		padding-right: 0.4rem;
		border-radius: 4px;
	}

	.meta-code .line.marked {
		background: oklch(65% 0.16 75 / 0.1);
	}

	.meta-code .k {
		color: oklch(82% 0.09 145);
	}

	.meta-code .v {
		color: oklch(88% 0.08 80);
	}

	.meta-code .p {
		color: oklch(70% 0.02 145);
	}

	.pin {
		display: inline-grid;
		place-items: center;
		width: 1.25rem;
		height: 1.25rem;
		margin-left: 0.5rem;
		border-radius: 50%;
		background: var(--accent-amber);
		color: var(--forest);
		font-family: var(--font-body);
		font-size: 0.7rem;
		font-weight: 700;
		line-height: 1;
		vertical-align: 0.1em;
	}

	.meta-caption {
		font-size: 0.9rem;
		color: var(--on-dark-muted);
	}

	.meta-notes {
		display: grid;
		gap: 0.55rem;
		margin: 0;
		padding: 0;
		list-style: none;
	}

	@media (min-width: 640px) {
		.meta-notes {
			grid-template-columns: repeat(2, minmax(0, 1fr));
			column-gap: 1.5rem;
		}
	}

	.meta-notes li {
		display: flex;
		align-items: flex-start;
		gap: 0.6rem;
		font-size: 0.9rem;
		line-height: 1.45;
		color: var(--on-dark);
	}

	.meta-notes .pin {
		flex-shrink: 0;
		margin: 0.05rem 0 0;
	}

	/* ── Modellen ── */
	.models-section {
		padding-top: 0;
		padding-bottom: calc(var(--section-y) * 0.6);
		background: linear-gradient(180deg, transparent, var(--bg-sunken) 30%, var(--bg-sunken) 70%, transparent);
	}

	.models {
		display: grid;
		gap: 1.5rem;
	}

	@media (min-width: 900px) {
		.models {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
	}

	.model-inner {
		display: grid;
		gap: 1.4rem;
		height: 100%;
		padding: clamp(1.5rem, 3.5vw, 2.25rem);
		align-content: start;
	}

	.model {
		transition:
			transform var(--dur) var(--ease-spring),
			box-shadow var(--dur) var(--ease-spring);
	}

	.model:hover {
		transform: translateY(-4px);
		box-shadow:
			inset 0 0 0 1px var(--line),
			var(--shadow-hover);
	}

	.model-head {
		display: flex;
		align-items: center;
		gap: 1rem;
	}

	.model-logo {
		width: 4rem;
		height: 4rem;
		flex-shrink: 0;
		border-radius: var(--radius);
		object-fit: contain;
		background: var(--primary-soft);
		padding: 0.4rem;
	}

	.model-head h3 {
		margin-top: 0.4rem;
		font-size: clamp(2.2rem, 3.6vw, 2.8rem);
		line-height: 0.95;
	}

	.model-text {
		color: var(--text-muted);
	}

	.stats {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 0.75rem;
		margin: 0;
	}

	.stat {
		display: flex;
		flex-direction: column-reverse;
		gap: 0.3rem;
		padding: 1rem 1.1rem;
		border-radius: var(--radius);
		background: var(--surface-tint);
	}

	.stat dd {
		margin: 0;
		font-family: var(--font-heading);
		font-size: clamp(2.2rem, 4vw, 2.8rem);
		line-height: 0.9;
		color: var(--primary);
	}

	.stat dt {
		font-size: 0.85rem;
		line-height: 1.35;
		color: var(--text-muted);
	}

	.model-links {
		display: flex;
		flex-wrap: wrap;
		gap: 0.6rem;
		margin-top: auto;
	}

	.license {
		display: flex;
		align-items: flex-start;
		gap: 0.7rem;
		max-width: 70ch;
		margin-top: 2rem;
		color: var(--text-muted);
		font-size: 0.95rem;
	}

	.license :global(svg) {
		margin-top: 0.15rem;
		color: var(--primary);
	}

	.private {
		display: flex;
		gap: 1.25rem;
		align-items: flex-start;
		margin-top: 1.5rem;
		padding: clamp(1.5rem, 3.5vw, 2.25rem);
		border-radius: var(--radius-lg);
		background: var(--amber-soft);
		box-shadow: inset 0 0 0 1px oklch(65% 0.16 75 / 0.25);
	}

	.private-icon {
		display: grid;
		place-items: center;
		flex-shrink: 0;
		width: 3.25rem;
		height: 3.25rem;
		border-radius: var(--radius);
		background: var(--card-bg);
		color: var(--amber-ink);
		box-shadow: var(--shadow-sm);
	}

	.private h3 {
		font-size: clamp(1.8rem, 3vw, 2.3rem);
		line-height: 1;
		margin-bottom: 0.5rem;
	}

	.private p {
		color: var(--text-main);
		max-width: 75ch;
	}

	/* ── Contact ── */
	.cta-section {
		padding-block: calc(var(--section-y) * 0.6) var(--section-y);
	}

	.cta {
		display: grid;
		gap: 2rem;
		padding: clamp(1.75rem, 4vw, 3.5rem);
		border-radius: var(--radius-xl);
		background:
			radial-gradient(34rem 20rem at 100% 100%, oklch(45% 0.1 80 / 0.35), transparent 70%),
			var(--forest);
	}

	.cta-copy {
		display: grid;
		gap: 1.1rem;
		justify-items: start;
	}

	.cta-title {
		font-size: clamp(2.4rem, 5vw, 3.8rem);
		line-height: 0.95;
		color: var(--on-dark);
	}

	.cta-text {
		font-size: clamp(1.05rem, 1.6vw, 1.25rem);
		line-height: 1.6;
		color: var(--on-dark-muted);
		max-width: 60ch;
	}
</style>
