<script lang="ts">
    import { Progress } from '@skeletonlabs/skeleton-svelte';
</script>

<Progress value={null} class="items-center w-fit">
    <Progress.Circle>
        <Progress.CircleTrack />
        <Progress.CircleRange />
    </Progress.Circle>
</Progress>