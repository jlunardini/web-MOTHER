<script lang="ts">
    import { page, Link, inertia } from "@inertiajs/svelte";
    import { CirclePlus, LogIn, LogOut } from "@lucide/svelte";
    import type { Snippet } from "svelte";
    import Alert from "@/components/Alert.svelte";
    import Theme from "@/components/Theme.svelte";
    import Settings from "@/components/Settings.svelte";

    let { children }: { children: Snippet } = $props();
</script>

<main class="mx-auto max-w-2xl my-6 px-6 md:my-12">
    <nav
        class="flex justify-between items-center border-b dark:border-zinc-700 pb-2 mb-8"
    >
        <h1 class="font-bold">
            <Link href="/">{$page.props.name}</Link>
        </h1>

        <div class="inline-flex gap-3">
            <Theme />
            {#if !$page.props.auth.user}
                <Link href="/login"><LogIn size={16} /></Link>
            {/if}
            <Settings />
        </div>
    </nav>

    {#if $page.props.flash}
        <Alert>{@html $page.props.flash}</Alert>
    {/if}

    {@render children()}
</main>
