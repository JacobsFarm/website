<script>
	import * as m from '$lib/paraglide/messages.js';
	import { reveal } from '$lib/actions/reveal.js';
	import { links } from '$lib/config/links.js';
	import Seo from '$lib/components/Seo.svelte';
	import PageHeader from '$lib/components/PageHeader.svelte';
	import DealerSection from '$lib/components/DealerSection.svelte';
	import Icon from '$lib/components/Icon.svelte';

	const summary = [m.collab_card1, m.collab_card2, m.collab_card3, m.collab_card4];

	const areas = [
		{ icon: 'eye', title: m.collab_a1_title, text: m.collab_a1_text },
		{ icon: 'code', title: m.collab_a2_title, text: m.collab_a2_text },
		{ icon: 'wrench', title: m.collab_a3_title, text: m.collab_a3_text },
		{ icon: 'home', title: m.collab_a4_title, text: m.collab_a4_text }
	];

	const steps = [
		{ title: m.collab_s1_title, text: m.collab_s1_text },
		{ title: m.collab_s2_title, text: m.collab_s2_text },
		{ title: m.collab_s3_title, text: m.collab_s3_text }
	];
</script>

<Seo title={m.collab_seo()} description={m.collab_lead()} />

<PageHeader eyebrow={m.collab_eyebrow()} title={m.collab_title()} lead={m.collab_lead()}>
	{#snippet actions()}
		<a href={links.telegram} target="_blank" rel="noopener noreferrer" class="btn btn--solid btn--lg">
			<Icon name="telegram" size={18} />
			{m.collab_btn_join()}
			<span class="btn__icon btn__icon--up"><Icon name="arrow-up-right" /></span>
		</a>
		<a href="#dealers" class="btn btn--ghost btn--lg">
			{m.collab_btn_dealer()}
		</a>
	{/snippet}

	{#snippet aside()}
		<div class="card">
			<h2 class="card-title">{m.collab_card_title()}</h2>
			<ul class="list">
				{#each summary as label}
					<li>
						<span class="mark"><Icon name="check" size={15} stroke={2} /></span>
						<span>{label()}</span>
					</li>
				{/each}
			</ul>
		</div>
	{/snippet}
</PageHeader>

<section class="section why">
	<div class="container">
		<div class="section-head" use:reveal>
			<span class="eyebrow">{m.collab_why_eyebrow()}</span>
			<h2 class="h-section">{m.collab_why_title()}</h2>
			<p class="lead">{m.collab_why_p1()}</p>
			<p>{m.collab_why_p2()}</p>
		</div>

		<ul class="areas" use:reveal={{ stagger: 80 }}>
			{#each areas as area}
				<li class="box">
					<span class="icon"><Icon name={area.icon} size={20} /></span>
					<h3>{area.title()}</h3>
					<p class="muted">{area.text()}</p>
				</li>
			{/each}
		</ul>
	</div>
</section>

<section class="section how">
	<div class="container">
		<div class="section-head" use:reveal>
			<span class="eyebrow">{m.collab_how_eyebrow()}</span>
			<h2 class="h-section">{m.collab_how_title()}</h2>
			<p class="lead">{m.collab_how_lead()}</p>
		</div>

		<ol class="steps" use:reveal={{ stagger: 100 }}>
			{#each steps as step, i}
				<li class="box">
					<span class="num">0{i + 1}</span>
					<h3>{step.title()}</h3>
					<p class="muted">{step.text()}</p>
				</li>
			{/each}
		</ol>

		<aside class="credit" use:reveal>
			<h3>{m.collab_credit_title()}</h3>
			<p>{m.collab_credit_text()}</p>
		</aside>
	</div>
</section>

<section class="cta-section">
	<div class="container">
		<div class="cta" use:reveal>
			<h2 class="cta-title">{m.collab_join_title()}</h2>
			<p class="cta-text">{m.collab_join_text()}</p>
			<div class="btn-row">
				<a href={links.telegram} target="_blank" rel="noopener noreferrer" class="btn btn--amber btn--lg">
					<Icon name="telegram" size={18} />
					{m.collab_btn_join()}
					<span class="btn__icon btn__icon--up"><Icon name="arrow-up-right" /></span>
				</a>
				<a href={links.github} target="_blank" rel="noopener noreferrer" class="btn btn--ghost-dark btn--lg">
					<Icon name="github" size={18} />
					GitHub
				</a>
			</div>
		</div>
	</div>
</section>

<DealerSection />

<style>
	.card-title,
	.box h3,
	.credit h3 {
		font-family: var(--font-heading);
		font-weight: 400;
		line-height: 0.95;
		text-transform: uppercase;
	}

	.card {
		display: grid;
		gap: 1.25rem;
		padding: clamp(1.5rem, 3.5vw, 2.25rem);
		border-radius: var(--radius-xl);
		background: var(--forest);
		box-shadow: var(--shadow-lg);
		color: var(--on-dark);
	}

	.card-title {
		font-size: clamp(2rem, 3.6vw, 2.6rem);
		color: var(--on-dark);
	}

	.list {
		display: grid;
		gap: 0.75rem;
		margin: 0;
		padding: 0;
		list-style: none;
	}

	.list li {
		display: flex;
		align-items: flex-start;
		gap: 0.7rem;
		line-height: 1.45;
	}

	.mark {
		display: grid;
		place-items: center;
		flex-shrink: 0;
		width: 1.5rem;
		height: 1.5rem;
		border-radius: 50%;
		background: oklch(100% 0 0 / 0.12);
		color: var(--accent-amber);
	}

	.why {
		padding-top: 1rem;
		padding-bottom: 0;
	}

	.areas,
	.steps {
		display: grid;
		gap: 1rem;
		margin: 0;
		padding: 0;
		list-style: none;
	}

	.box {
		display: grid;
		gap: 0.9rem;
		align-content: start;
		padding: clamp(1.5rem, 3vw, 2.25rem);
		border-radius: var(--radius-lg);
		background: var(--card-bg);
		box-shadow: inset 0 0 0 1px var(--line);
	}

	.box h3 {
		font-size: clamp(1.7rem, 2.8vw, 2.1rem);
	}

	.muted {
		color: var(--text-muted);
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

	.num {
		font-family: var(--font-heading);
		font-size: 2rem;
		line-height: 1;
		color: var(--primary);
	}

	.credit {
		display: grid;
		gap: 0.75rem;
		margin-top: 1rem;
		padding: clamp(1.5rem, 3.5vw, 2.25rem);
		border-radius: var(--radius-lg);
		background: var(--amber-soft);
	}

	.credit h3 {
		font-size: clamp(1.8rem, 3vw, 2.3rem);
	}

	.credit p {
		max-width: 75ch;
	}

	.cta-section {
		padding-bottom: var(--section-y);
	}

	.cta {
		display: grid;
		gap: 1.25rem;
		justify-items: start;
		padding: clamp(1.75rem, 4vw, 3.5rem);
		border-radius: var(--radius-xl);
		background: var(--forest);
	}

	.cta-title {
		font-size: clamp(2.4rem, 5vw, 3.8rem);
		line-height: 0.95;
		color: var(--on-dark);
	}

	.cta-text {
		max-width: 60ch;
		color: var(--on-dark-muted);
	}

	@media (min-width: 800px) {
		.areas {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
	}

	@media (min-width: 1000px) {
		.steps {
			grid-template-columns: repeat(3, minmax(0, 1fr));
		}
	}
</style>
