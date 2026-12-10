<script>
  import { base } from '$app/paths';
  import ArticleBody from '$lib/components/Article/ArticleBody.svelte';
  import ChartsDropdown from '$lib/components/Portfolio/ChartsDropdown.svelte';
  import DetailDropdown from '$lib/components/Portfolio/DetailDropdown.svelte';
  import NarrativeRail from '$lib/components/Portfolio/NarrativeRail.svelte';
  import StoryHeader from '$lib/components/Portfolio/StoryHeader.svelte';
  import VerticalVideoStack from '$lib/components/Portfolio/VerticalVideoStack.svelte';
  import WorkSamplesGrid from '$lib/components/Portfolio/WorkSamplesGrid.svelte';

  const sampleCards = [
    {
      outlet: 'Reuters',
      title:
        'Who likes Flock cameras? Reuters/Ipsos polled 1,000 Americans to find out',
      href: 'https://www.reuters.com/world/us/who-likes-flock-ai-cameras-reutersipsos-polled-1000-americans-find-out-2026-09-11/',
    },
    {
      outlet: 'The Advocate',
      title:
        '‘Honor your oath’: Hundreds confront NYU Langone hospital over cuts to trans youth care',
      href: 'https://www.advocate.com/health/transgender-health/nyu-langone-protest-trans-youth',
    },
    {
      outlet: 'Github',
      title:
        'Marine Park residents have worried about aging trees for years. Are parks officials listening?',
      href: 'https://jack-walk.github.io/marine-park-trees/',
    },
    {
      outlet: 'The Advocate',
      title:
        'Dutch prime minister, Zohran Mamdani visit LGBTQ+ archive — and hear from young New Yorkers it serves',
      href: 'https://www.advocate.com/news/zohran-mamdani-rob-jetten-lgbtq',
    },
  ];

  const chartDropdownGroups = [
    {
      heading: 'Stock performance',
      singleColumn: true,
      open: true,
      charts: [
        {
          title: 'How Tencent stocks have performed',
          src: 'https://www.datawrapper.de/_/5fmE8/',
        },
        {
          title: 'Quantum technology stocks',
          src: 'https://datawrapper.dwcdn.net/C72MD/1/',
        },
        {
          title: "How Elon Musk's companies have performed",
          src: 'https://datawrapper.dwcdn.net/xcoUo/1/',
          height: 400,
        },
      ],
    },
    {
      heading: 'Polling charts',
      singleColumn: true,
      charts: [
        {
          title: 'Flock cameras',
          src: 'https://www.datawrapper.de/_/vETFY/?v=3',
        },
        {
          title: 'Who has a better approach to the economy?',
          src: 'https://www.datawrapper.de/_/TzFfQ/',
        },
        {
          title: "Trump's approval back at lowest level of second term",
          src: 'https://www.datawrapper.de/_/9Mqt0/?v=3',
        },
        {
          title: 'After a peace deal, the US position with Iran is ...',
          src: 'https://www.datawrapper.de/_/tSV93/',
        },
      ],
    },
    {
      heading: 'Climate and health trends',
      charts: [
        {
          title: 'CO2 levels on the rise',
          src: 'https://www.datawrapper.de/_/jywnK/',
        },
        {
          title: 'U.S. measles cases by week',
          src: 'https://www.datawrapper.de/_/qMpnf/',
        },
        {
          title: 'Government API chart',
          src: 'https://www.datawrapper.de/_/3Zrj4/',
        },
      ],
    },
  ];

  const pollingChartGroup = chartDropdownGroups.find(
    (group) => group.heading === 'Polling charts'
  );
</script>

<svelte:head>
  <title>Reuters Internship Portfolio | Jack Walker</title>
  <meta
    name="description"
    content="A summer internship portfolio with reporting notes, embeds, and reusable component-driven story sections."
  />
</svelte:head>

<StoryHeader
  headline="Jack Walker vs. Audio Files"
  accentText="Audio Files"
  subheadline="From June to September, I wrote code, visualized data, and more."
  byline="By <strong><a href='https://jackwalker.xyz'>Jack Walker</a></strong> | September 28, 2026"
  imageSrc="static/photos/in-the-stu.jpg"
  imageAlt="Two people in a radio studio smile at the camera."
/>

<NarrativeRail align="wide" compact={true}>
  <ArticleBody>
    <p>
      I spent 12 weeks writing code in Times Square. That’s where Reuters
      headquarters its U.S. operations, and where I got to intern on the
      newsroom’s News Applications Desk. For three months, I worked alongside
      numerous talented data journalists, automating charts, developing web
      interactives, reporting on financial trends, analyzing polling data and
      more. Here’s a look at some of my favorite projects from the summer.
    </p>
  </ArticleBody>
</NarrativeRail>

<VerticalVideoStack
  mediaTopOffset="0.5rem"
  videos={[
    {
      title: 'A chat about birding',
      src: '/videos/birding.mp4',
      poster: '/videos/homepage-scroll.gif',
      cover: true,
      caption: 'Talking about BIRDS!',
    },
  ]}
>
  <ArticleBody>
    <h3 class="section-header">Automating charts</h3>
    <p>
      The main focus of my internship was chart automation. My team wrote code
      that generated graphics with the latest figures from live-updating
      datasets. This helped reporters embed up-to-date charts into their stories
      with the press of a button.
    </p>

    <p>
      To do this, I wrote Python scripts that piped data into Datawrapper's API,
      generating charts for stock values, ETF sales, SPAC growth and more on
      demand. I also pulled API data to power several charts, like measles case
      numbers and CO2 readings collected at the Mauna Loa monitoring site in
      Hawai’i.
    </p>

    <p>
      I took the lead on graphics for <a
        href="https://www.reuters.com/markets/global-markets-technicals-2026-07-13/"
        target="_blank"
        rel="noopener noreferrer">Mapping the Market</a
      >, a daily financial column, and contributed charts to
      <a
        href="https://www.youtube.com/playlist?list=PLZhRxE9191zNaeyyMWJM0OL4QE__u0q6u"
        target="_blank"
        rel="noopener noreferrer">Econ World</a
      >, a Reuters finance podcast. Meanwhile, I helped manage an extensive
      database of existing pipelines.
    </p>

    <section class="chart-dropdowns" aria-label="Data visualizations">
      {#each chartDropdownGroups.filter((group) => group.heading !== 'Polling charts') as group (group.heading)}
        <ChartsDropdown
          heading={group.heading}
          charts={group.charts}
          open={group.open ?? false}
          singleColumn={group.singleColumn ?? false}
        />
      {/each}
    </section>
  </ArticleBody>
</VerticalVideoStack>

<VerticalVideoStack
  mediaTopOffset="0.5rem"
  videos={[
    {
      title: 'Trending stories embed',
      src: '/videos/trending.mp4',
      poster: '/videos/trending-poster.jpg',
      ratio: '3 / 4',
      darkFrame: true,
      caption: "Look! It's my trending stories embed!",
    },
  ]}
>
  <ArticleBody>
    <h3 class="section-header">Interactive web embeds</h3>
    <p>
      As an intern, I also developed embeds for the Reuters website using
      JavaScript's SvelteKit framework.
    </p>

    <p>
      I coded an interactive that showed users the top four most-read news
      stories on the Reuters website at any given moment. This required pulling
      engagement data from an internal Reuters API, then using Svelte to
      visualize and style the interactive across mobile and desktop formats.
    </p>
  </ArticleBody>
</VerticalVideoStack>

<VerticalVideoStack
  mediaTopOffset="0.5rem"
  videos={[
    {
      title: 'Gender-affirming care rally',
      src: '/videos/trans-care.mp4',
      poster: '/videos/trending-poster.jpg',
      cover: true,
      caption: 'A rally for gender-affirming care.',
    },
  ]}
>
  <ArticleBody>
    <p>
      I also developed an embed that allowed our homepage team to feature two
      charts side by side. Check out the <a
        href="https://www.reuters.com/world/us/elections/"
        target="_blank"
        rel="noopener noreferrer">Reuters midterm elections page</a
      > to see my code in action!
    </p>
  </ArticleBody>
</VerticalVideoStack>

<NarrativeRail align="wide" compact={true}>
  <ArticleBody>
    <h3 class="section-header">Financial reporting</h3>
    <p>
      I also used my data perspective to contribute occasional reporting on
      financial news stories. Ahead of policy-rate decisions by the Bank of
      Japan and the European Central Bank, I analyzed what economists predicted
      would happen and reported my findings in live blog posts.
    </p>

    <DetailDropdown heading="Bank of Japan forecast"
      ><a
        class="reuters-preview boj-preview"
        href="https://www.reuters.com/world/live-bank-japan-set-hold-rates-tokyo-intervenes-boost-yen-2026-07-31/?arena_mid=W9dcHq2k06OFF6Me0zjh&arena_post_slug=the-decision-was-in-line-with-expectations"
        target="_blank"
        rel="noopener noreferrer"
        aria-label="Open Reuters Bank of Japan live page"
      >
        <img
          src={`${base}/blog2.png`}
          alt="Reuters Bank of Japan live page preview"
        />
      </a>
    </DetailDropdown>

    <DetailDropdown heading="European Central Bank forecast" tight={true}>
      <img
        class="reuters-preview"
        src={`${base}/ecb-long.png`}
        alt="European Central Bank live blog preview"
      />
    </DetailDropdown>

    <h3 class="section-header">Polling analysis</h3>
    <p>
      Finally, I helped develop graphics from our Reuters/Ipsos polls,
      identifying noteworthy trends in survey responses and representing them
      visually. I even got the chance to report on some of our poll findings,
      writing about the perception of Flock cameras across
      <a
        href="https://www.reuters.com/world/us/who-likes-flock-ai-cameras-reutersipsos-polled-1000-americans-find-out-2026-09-11/"
        target="_blank"
        rel="noopener noreferrer">party, income, gender and education lines</a
      >.
    </p>

    {#if pollingChartGroup}
      <section class="chart-dropdowns" aria-label="Polling results">
        <ChartsDropdown
          heading={pollingChartGroup.heading}
          charts={pollingChartGroup.charts}
          open={pollingChartGroup.open ?? false}
          singleColumn={pollingChartGroup.singleColumn ?? false}
        />
      </section>
    {/if}
  </ArticleBody>
</NarrativeRail>

<VerticalVideoStack
  mediaTopOffset="0.5rem"
  videos={[
    {
      title: 'View from 3 Times Square',
      src: '/selfie.JPG',
      image: true,
      caption: 'The view from 3 Times Square!',
    },
  ]}
>
  <ArticleBody>
    <h3 class="section-header">Looking back... and ahead?</h3>
    <p>
      I want to thank all the colleagues who supported me this summer at
      Reuters. That includes my editor, Ben Welsh, and the rest of the
      small-but-mighty News Applications Desk, Grant Smith and Casey Miller.
      Many thanks also to Basmah Fahim, who runs the (worldwide!) internship
      program. Thanks to Ben Kellerman for helping me explore graphics
      reporting, and the Craig Newmark School of Journalism at CUNY for making
      my internship possible. I'm also grateful to all the journalists who got
      coffee with me this summer, or answered the 1,000 questions I had about
      their work. Lastly, shout out to my New York City co-interns Claudia Alizo
      and Jordan Tovin, who are both incredibly talented.
    </p>

    <p>
      This fall, I’m excited to share that I’ll be <span class="blue-emphasis"
        >sticking around Reuters as part of a new U.S. elections data team.</span
      >
      Many, many thanks to Oriana Niño and Anthony Pesce for the opportunity. I’ll
      also be back freelance reporting on LGBTQ+ issues for
      <a
        href="https://www.advocate.com/health/transgender-health/nyu-langone-protest-trans-youth"
        target="_blank"
        rel="noopener noreferrer">The Advocate</a
      >
      and
      <a
        href="https://www.them.us/news/zohran-mamdani-rob-jetten-lgbtq"
        target="_blank"
        rel="noopener noreferrer">Them</a
      >, and finishing up my final semester at CUNY.
    </p>

    <p>
      Many times this summer, I took in the view from the Reuters office and
      imagined what younger me might see there. Working in a skyscraper in New
      York City would have once been unfathomable, and being part of one of the
      world’s biggest newsrooms has defied the wildest expectations I once held
      for myself. For that, I feel very grateful.
    </p>
  </ArticleBody>
</VerticalVideoStack>

<WorkSamplesGrid sectionTitle="More from me" items={sampleCards} />

<style lang="scss">
  .chart-dropdowns {
    margin-bottom: var(--spacing-lg);
  }

  .chart-dropdowns :global(.charts-dropdown-wrap) {
    width: 100%;
    margin-left: 0;
    margin-right: 0;
  }

  .reuters-preview {
    display: block;
    margin-top: var(--spacing-md);
    margin-left: auto;
    margin-right: auto;
    width: min(100%, 34rem);
  }

  .boj-preview {
    margin-top: 0;
  }

  .reuters-preview img {
    display: block;
    width: 100%;
    border: var(--border-width-thin) solid var(--color-border);
  }

  :global(.work-samples) {
    margin-top: 4rem !important;
    margin-bottom: 4rem !important;
  }

  .blue-emphasis {
    color: #d64000;
    font-weight: inherit;
  }
</style>
