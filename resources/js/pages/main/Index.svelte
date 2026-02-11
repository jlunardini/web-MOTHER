<script lang="ts">
    import { page, Link } from "@inertiajs/svelte";
    import type { Post } from "@/types";
    import App from "@/layouts/App.svelte";
    import Alert from "@/components/Alert.svelte";
    import Pagination from "@/components/Pagination.svelte";

    interface Props {
        posts: {
            data: Post[];
            prev_page_url: string;
            next_page_url: string;
        };
    }

    let { posts }: Props = $props();
</script>

<svelte:head>
    <title>{$page.props.name}</title>
</svelte:head>

<App>
 <p>Dashboard</p>
</App>
