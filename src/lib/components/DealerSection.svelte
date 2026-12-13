<script>
	import * as m from '$lib/paraglide/messages.js';
	import { reveal } from '$lib/actions/reveal.js';
	import { base } from '$app/paths';
	import { links } from '$lib/config/links.js';
	import Icon from '$lib/components/Icon.svelte';

	const mailto = `mailto:${links.email}?subject=${encodeURIComponent('Dealer – CowCatcher AI')}`;

	const summary = [
		{ allowed: true, label: m.dealers_card_yes1 },
		{ allowed: true, label: m.dealers_card_yes2 },
		{ allowed: true, label: m.dealers_card_yes3 },
		{ allowed: false, label: m.dealers_card_no1 },
		{ allowed: false, label: m.dealers_card_no2 }
	];

	const rules = [
		{ icon: 'wrench', title: m.dealers_r1_title, text: m.dealers_r1_text },
		{ icon: 'download', title: m.dealers_r2_title, text: m.dealers_r2_text },
		{ icon: 'tag', title: m.dealers_r3_title, text: m.dealers_r3_text },
		{ icon: 'code', title: m.dealers_r4_title, text: m.dealers_r4_text },
		{ icon: 'check-circle', title: m.dealers_r5_title, text: m.dealers_r5_text },
		{ icon: 'camera', title: m.dealers_r6_title, text: m.dealers_r6_text }
	];

	const fees = [
		{ paid: false, title: m.dealers_free_title, items: [m.dealers_free1, m.dealers_free2, m.dealers_free3] },
		{ paid: true, title: m.dealers_paid_title, items: [m.dealers_paid1, m.dealers_paid2, m.dealers_paid3] }
	];
</script>

<div id="dealers" class="dealers">
	<div class="container">
		<div class="dealer-head" use:reveal>
			<div class="dealer-intro">
				<span class="eyebrow">{m.dealers_eyebrow()}</span>
				<h2 class="h-section">{m.dealers_title()}</h2>
				<p class="lead">{m.dealers_lead()}</p>
				<div class="btn-row">
					<a href={mailto} class="btn btn--solid btn--lg">
						<Icon name="mail" size={18} />
						{m.dealers_btn_mail()}
						<span class="btn__icon"><Icon name="arrow-right" /></span>
					</a>
					<a href={links.telegram} target="_blank" rel="noopener noreferrer" class="btn btn--ghost btn--lg">
						<Icon name="telegram" size={18} />
						{m.dealers_btn_telegram()}
					</a>
				</div>
			</div>

			<div class="card">
				<h3 class="card-title">{m.dealers_card_title()}</h3>
				<ul class="list">
					{#each summary as item}
						<li class:no={!item.allowed}>
							<span class="mark"><Icon name={item.allowed ? 'check' : 'lock'} size={15} stroke={2} /></span>
							<span>{item.label()}</span>
						</li>
					{/each}
				</ul>
			</div>
		</div>
	</div>
</div>

<!-- Waarom er dealers zijn -->
<section class="section intro">
	<div class="container">
		<div class="intro-grid">
			<div class="story" use:reveal>
				<span class="eyebrow">{m.dealers_intro_eyebrow()}</span>
				<h2 class="h-section">{m.dealers_intro_title()}</h2>
				<p>{m.dealers_intro_p1()}</p>
				<p>{m.dealers_intro_p2()}</p>
				<p>{m.dealers_intro_p3()}</p>
				<p>{m.dealers_intro_p4()}</p>
			</div>

			<div class="choice" use:reveal={{ stagger: 100 }}>
				<article class="box self">
					<h3>{m.dealers_intro_self_title()}</h3>
					<p>{m.dealers_intro_self_text()}</p>
					<a href="{base}/installation/" class="btn btn--solid">
						{m.dealers_intro_self_link()}
						<span class="btn__icon"><Icon name="arrow-right" /></span>
					</a>
				</article>
				<article class="box">
					<h3>{m.dealers_intro_help_title()}</h3>
					<p class="muted">{m.dealers_intro_help_text()}</p>
				</article>
				<article class="box paid">
					<h3>{m.dealers_intro_map_title()}</h3>
					<p>{m.dealers_intro_map_text()}</p>
				</article>
			</div>
		</div>
	</div>
</section>

<section class="section rules">
	<div class="container">
		<div class="section-head section-head--split" use:reveal>
			<span class="eyebrow">{m.dealers_rules_eyebrow()}</span>
			<h2 class="h-section">{m.dealers_rules_title()}</h2>
			<p class="lead">{m.dealers_rules_lead()}</p>
		</div>

		<ol class="grid" use:reveal={{ stagger: 80 }}>
			{#each rules as rule}
				<li class="box">
					<span class="icon"><Icon name={rule.icon} size={20} /></span>
					<h3>{rule.title()}</h3>
					<p class="muted">{rule.text()}</p>
				</li>
			{/each}
		</ol>
	</div>
</section>

<section class="section fees-section">
	<div class="container">
		<div class="section-head" use:reveal>
			<span class="eyebrow">{m.dealers_money_eyebrow()}</span>
			<h2 class="h-section">{m.dealers_money_title()}</h2>
			<p class="lead">{m.dealers_money_lead()}</p>
		</div>

		<div class="fees" use:reveal={{ stagger: 120 }}>
			{#each fees as fee}
				<article class="box" class:paid={fee.paid}>
					<h3>{fee.title()}</h3>
					<ul class="list">
						{#each fee.items as item}
							<li>
								<span class="mark"><Icon name="check" size={15} stroke={2} /></span>
								<span>{item()}</span>
							</li>
						{/each}
					</ul>
				</article>
			{/each}
		</div>
		<p class="note muted" use:reveal>{m.dealers_money_note()}</p>

		<aside class="goal" use:reveal>
			<h3>{m.dealers_goal_title()}</h3>
			<p>{m.dealers_goal_text()}</p>
			<p>{m.dealers_goal_hw()}</p>
		</aside>
	</div>
</section>

<section class="cta-section">
	<div class="container">
		<div class="cta" use:reveal>
			<h2 class="cta-title">{m.dealers_cta_title()}</h2>
			<p class="cta-text">{m.dealers_cta_text()}</p>
			<div class="btn-row">
				<a href={mailto} class="btn btn--amber btn--lg">
					<Icon name="mail" size={18} />
					{links.email}
					<span class="btn__icon"><Icon name="arrow-right" /></span>
				</a>
				<a href={links.telegram} target="_blank" rel="noopener noreferrer" class="btn btn--ghost-dark btn--lg">
					<Icon name="telegram" size={18} />
					{m.dealers_btn_telegram()}
				</a>
			</div>
		</div>
	</div>
</section>

<style>
	.card-title,
	.box h3,
	.goal h3 {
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
		background: var(--primary-soft);
		color: var(--primary);
	}

	.card .mark {
		background: oklch(100% 0 0 / 0.12);
		color: var(--accent-amber);
	}

	.card li.no {
		color: var(--on-dark-muted);
	}

	.dealers {
		padding-top: var(--section-y);
		border-top: 1px solid var(--line);
		scroll-margin-top: 5rem;
	}

	.dealer-head {
		display: grid;
		gap: 2.5rem;
		align-items: center;
	}

	.dealer-intro {
		display: grid;
		gap: 1.1rem;
		justify-items: start;
	}

	.intro {
		padding-top: var(--section-y);
		padding-bottom: 0;
	}

	.intro-grid {
		display: grid;
		gap: 2.5rem;
		align-items: start;
	}

	.story {
		display: grid;
		gap: 1.1rem;
		justify-items: start;
		max-width: 65ch;
		line-height: 1.65;
	}

	.choice {
		display: grid;
		gap: 1rem;
	}

	.self {
		justify-items: start;
		background: var(--primary-soft);
	}

	.grid,
	.fees {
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

	.box.paid {
		background: var(--amber-soft);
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

	.fees-section {
		padding-top: 0;
	}

	.note {
		max-width: 70ch;
		margin-top: 1.25rem;
	}

	.goal {
		display: grid;
		gap: 0.75rem;
		margin-top: 2.5rem;
		padding: clamp(1.5rem, 3.5vw, 2.25rem);
		border-radius: var(--radius-lg);
		background: var(--surface-tint);
	}

	.goal h3 {
		font-size: clamp(1.8rem, 3vw, 2.3rem);
	}

	.goal p {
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
		.grid,
		.fees {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
	}

	@media (min-width: 1000px) {
		.dealer-head {
			grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.9fr);
			gap: 4rem;
		}

		.intro-grid {
			grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.9fr);
			gap: 4rem;
		}
	}

	@media (min-width: 1100px) {
		.grid {
			grid-template-columns: repeat(3, minmax(0, 1fr));
		}
	}
</style>
