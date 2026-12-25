<script>
  const links = [
    { label: 'Home', href: '#home' },
    { label: 'About', href: '#about' },
    { label: 'Services', href: '#services' },
    { label: 'Contact', href: '#contact' }
  ];
</script>

<header class="navbar">
  <a class="brand" href="#home" aria-label="Home">carbonwtf</a>

  <nav aria-label="Main navigation">
    {#each links as link}
      <a href={link.href}>{link.label}</a>
    {/each}
  </nav>
</header>

<style>
  :global(*) {
    box-sizing: border-box;
  }

  :global(body) {
    margin: 0;
    font-family: Inter, ui-sans-serif, system-ui, sans-serif;
    background: #f8fafc;
  }

  .navbar {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: space-between;
    min-height: 72px;
    padding: 0 clamp(20px, 6vw, 80px);
    background: white;
    border-bottom: 1px solid #e8edf3;
  }

  .brand {
    color: #172554;
    font-size: 1.25rem;
    font-weight: 400;
    letter-spacing: -0.04em;
    text-decoration: none;
  }

  nav {
    display: flex;
    align-items: center;
    gap: 32px;
  }

  nav a {
    color: #475569;
    font-size: 0.95rem;
    font-weight: 500;
    text-decoration: none;
    transition: color 160ms ease;
  }

  nav a:hover {
    color: #2563eb;
  }


</style>
