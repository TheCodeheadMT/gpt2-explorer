<script lang="ts">
	// Course-map components and lessons for one explorer step (from steps.json,
	// exported by AI_Engineer/tools/export_explorer.py).
	import steps from '~/constants/course/steps.json';

	export let stepId: string;
	$: info = (steps.steps as Record<string, any>)[stepId];
</script>

{#if info && (info.components.length || info.lessons.length)}
	<div class="course-step">
		{#each info.components as c}
			<span class="chip">{c}</span>
		{/each}
		{#if info.lessons.length}
			<span class="lessons">
				Lessons
				{#each info.lessons as l, i}
					<a href={l.url} target="_blank">L{String(l.n).padStart(2, '0')}</a>{i < info.lessons.length - 1
						? ', '
						: ''}
				{/each}
			</span>
		{/if}
	</div>
{/if}

<style lang="scss">
	.course-step {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.3rem;
		margin-top: 0.3rem;
		font-size: 0.75rem;
	}
	.chip {
		padding: 0.05rem 0.45rem;
		border-radius: 999px;
		border: 1px solid #dd6b20;
		color: #9c4221;
		background: #fffaf0;
		font-weight: 600;
	}
	.lessons {
		color: #4b5563;
		a {
			color: #2b6cb0;
			text-decoration: underline;
		}
	}
</style>
