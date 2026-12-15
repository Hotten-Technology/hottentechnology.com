<script lang="ts">
    import '../theme.scss';
    import { Footer } from '@gxorge/gweb';
</script>

<main class="gweb-container">
    <slot />
</main>

<Footer copyright="© 2026 Hotten Technology">
    <a href="https://github.com/hotten-technology/">github</a> &middot;
    <a href="https://hotten.uk">hotten.uk</a> &middot;
    <a href="https://opfirellama.com">opfirellama.com</a> &middot;
    <a href="/legal">legal</a>
</Footer>
