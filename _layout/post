
<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{{ page.title }} | {{ site.title | default: "Derartu Dagne" }}</title>
  <meta name="description" content="{{ page.description | default: site.description }}">

  <style>
    :root {
      --bg: #090b14;
      --surface: #101421;
      --text: #eef1fa;
      --muted: #a2abc0;
      --line: rgba(174,188,220,.14);
      --purple: #9b8cff;
      --cyan: #67dff2;
    }

    [data-theme="light"] {
      --bg: #f7f8fc;
      --surface: #ffffff;
      --text: #171b2a;
      --muted: #596277;
      --line: rgba(30,41,70,.13);
      --purple: #6253d8;
      --cyan: #087f9c;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      font-family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      line-height: 1.8;
      transition: background .2s, color .2s;
    }

    a {
      color: var(--cyan);
      text-decoration: none;
    }

    a:hover {
      color: var(--purple);
    }

    button {
      font: inherit;
    }

    .wrap {
      width: min(760px, calc(100% - 40px));
      margin: auto;
    }

    nav {
      padding: 20px 0;
      border-bottom: 1px solid var(--line);
    }

    nav .wrap {
      width: min(900px, calc(100% - 40px));
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
    }

    .brand {
      color: var(--text);
      font-weight: 750;
      white-space: nowrap;
    }

    .brand span {
      color: var(--purple);
    }

    .nav-right {
      display: flex;
      align-items: center;
      gap: 18px;
    }

    .nav-links {
      display: flex;
      gap: 20px;
      font-size: .85rem;
      color: var(--muted);
    }

    .nav-links a {
      color: inherit;
    }

    .nav-links a:hover {
      color: var(--cyan);
    }

    .theme {
      padding: 7px 10px;
      background: var(--surface);
      color: var(--text);
      border: 1px solid var(--line);
      border-radius: 7px;
      cursor: pointer;
      font-size: .8rem;
    }

    .back {
      display: inline-block;
      margin-top: 50px;
      font-size: .88rem;
    }

    header {
      padding: 35px 0;
    }

    .meta {
      color: var(--cyan);
      font-size: .8rem;
      margin-bottom: 15px;
    }

    h1 {
      font-size: clamp(2rem, 5vw, 3.2rem);
      line-height: 1.2;
      letter-spacing: -.045em;
      margin: 0 0 18px;
    }

    .description {
      color: var(--muted);
      font-size: 1.08rem;
      margin: 0;
    }

    .content {
      font-family: Georgia, "Times New Roman", serif;
      font-size: 1.12rem;
      line-height: 1.9;
      overflow-wrap: anywhere;
    }

    .content h1,
    .content h2,
    .content h3 {
      font-family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      line-height: 1.4;
      margin: 38px 0 14px;
    }

    .content h2 {
      font-size: 1.65rem;
    }

    .content h3 {
      font-size: 1.3rem;
    }

    .content p {
      margin: 17px 0;
    }

    .content ul,
    .content ol {
      padding-left: 28px;
    }

    .content li {
      margin: 7px 0;
    }

    .content code {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: .87em;
      background: var(--surface);
      border: 1px solid var(--line);
      padding: 2px 6px;
      border-radius: 4px;
    }

    .content pre {
      background: var(--surface);
      padding: 20px;
      border: 1px solid var(--line);
      border-radius: 10px;
      overflow-x: auto;
      margin: 22px 0;
    }

    .content pre code {
      padding: 0;
      border: none;
      background: none;
    }

    .content blockquote {
      border-left: 3px solid var(--purple);
      padding-left: 18px;
      color: var(--muted);
      margin: 22px 0;
    }

    .content img {
      max-width: 100%;
      height: auto;
      border-radius: 10px;
    }

    .article-footer {
      border-top: 1px solid var(--line);
      margin-top: 55px;
      padding: 25px 0 50px;
    }

    footer {
      border-top: 1px solid var(--line);
      padding: 22px 0;
      color: var(--muted);
      font-size: .8rem;
    }

    footer .wrap {
      width: min(900px, calc(100% - 40px));
    }

    @media (max-width: 600px) {
      nav .wrap {
        align-items: flex-start;
      }

      .nav-right {
        gap: 10px;
        flex-wrap: wrap;
        justify-content: flex-end;
      }

      .nav-links {
        gap: 10px;
        font-size: .75rem;
      }

      .back {
        margin-top: 32px;
      }
    }
  </style>
</head>

<body>

  <nav>
    <div class="wrap">
      <a class="brand" href="{{ '/' | relative_url }}">
        Derartu <span>Dagne</span>
      </a>

      <div class="nav-right">
        <div class="nav-links">
          <a href="{{ '/' | relative_url }}">Home</a>
          <a href="{{ '/' | relative_url }}#research">Research</a>
          <a href="{{ '/blog/' | relative_url }}">Blog</a>
        </div>

        <button class="theme" id="themeToggle" type="button">Light mode</button>
      </div>
    </div>
  </nav>

  <main class="wrap">

    <a class="back" href="{{ '/blog/' | relative_url }}">
      ← All articles
    </a>

    <header>
      <div class="meta">
        {{ page.date | date: "%B %d, %Y" }}
        {% if page.categories.size > 0 %}
          · {{ page.categories | join: ", " }}
        {% endif %}
      </div>

      <h1>{{ page.title }}</h1>

      {% if page.description %}
        <p class="description">{{ page.description }}</p>
      {% endif %}
    </header>

    <article class="content">
      {{ content }}
    </article>

    <div class="article-footer">
      <a href="{{ '/blog/' | relative_url }}">
        ← Explore more articles
      </a>
    </div>

  </main>

  <footer>
    <div class="wrap">
      © {{ site.time | date: "%Y" }} Derartu Dagne ·
      Research · Learning · Artificial Intelligence
    </div>
  </footer>

  <script>
    const root = document.documentElement;
    const button = document.getElementById("themeToggle");

    try {
      const saved = localStorage.getItem("derartu-site-theme");
      if (saved === "light" || saved === "dark") {
        root.dataset.theme = saved;
      }
    } catch (error) {}

    function update() {
      button.textContent =
        root.dataset.theme === "dark" ? "Light mode" : "Dark mode";
    }

    update();

    button.addEventListener("click", () => {
      root.dataset.theme =
        root.dataset.theme === "dark" ? "light" : "dark";

      try {
        localStorage.setItem("derartu-site-theme", root.dataset.theme);
      } catch (error) {}

      update();
    });
  </script>

</body>
</html>

```
