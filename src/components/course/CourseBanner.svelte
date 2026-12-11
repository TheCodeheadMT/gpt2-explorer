<script lang="ts">
	// Shown in WT-GPT mode: what the on-screen numbers are, and what is not built yet.
	import { base } from '$app/paths';
	import wtgpt from '~/constants/course/wtgpt.json';
	import steps from '~/constants/course/steps.json';

	const m = wtgpt.meta;
	let open = true;
</script>

<div class="course-banner" class:closed={!open}>
	<button class="toggle" on:click={() => (open = !open)} aria-expanded={open}>
		WT-GPT · Watchtower Net {open ? '▾' : '▸'}
	</button>
	{#if open}
		<p>
			The course's hand-sized GPT-2: V = {m.vocab_size}, T = {m.block_size}, C = {m.dimension},
			{m.attention_head_num} heads of size {m.dimension / m.attention_head_num}, {m.layer_num} layer.
			Every number matches the chapter examples and worksheets.
		</p>
		<p class="label">Built so far</p>
		<ul>
			{#each wtgpt.built as b}
				<li>{b.component} <span class="lesson">L{String(b.lesson).padStart(2, '0')}</span></li>
			{/each}
		</ul>
		<p class="note">
			Parts not built yet show placeholders. Prediction: {wtgpt.prediction}
		</p>
		<p class="links">
			<a href={`${steps.bookUrl}/toy_environment.html`} target="_blank">The Watchtower Net</a>
			· <a href={`${base}/`}>Switch to GPT-2</a>
		</p>
	{/if}
</div>

<style lang="scss">
	.course-banner {
		position: fixed;
		left: 1.5rem;
		bottom: 1.5rem;
		z-index: 900;
		width: 20rem;
		padding: 0.6rem 0.8rem;
		border-radius: 0.6rem;
		background: rgba(255, 251, 235, 0.95);
		border: 1px solid #dd6b20;
		box-shadow: 0 6px 18px rgba(0, 0, 0, 0.1);
		font-size: 0.8rem;
		color: #374151;
		&.closed {
			width: auto;
		}
	}
	.toggle {
		font-weight: 700;
		color: #9c4221;
	}
	p {
		margin-top: 0.35rem;
	}
	.label {
		font-weight: 600;
	}
	ul {
		margin-left: 1rem;
		list-style: disc;
	}
	.lesson,
	.note {
		color: #6b7280;
	}
	a {
		color: #2b6cb0;
		text-decoration: underline;
	}
</style>
