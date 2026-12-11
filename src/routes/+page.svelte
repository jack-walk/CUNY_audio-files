<script>
  import ArticleBody from '$lib/components/Article/ArticleBody.svelte';
  import AudioPlayer from '$lib/components/Media/AudioPlayer.svelte';
  import Image from '$lib/components/Media/Image.svelte';
  import NarrativeRail from '$lib/components/Portfolio/NarrativeRail.svelte';
  import StoryHeader from '$lib/components/Portfolio/StoryHeader.svelte';
  import VerticalVideoStack from '$lib/components/Portfolio/VerticalVideoStack.svelte';
  import WorkSamplesGrid from '$lib/components/Portfolio/WorkSamplesGrid.svelte';

  const sampleCards = [
    {
      outlet: 'The Advocate',
      title: "Men's knitting groups are helping male crafters fit in",
      href: 'https://www.advocate.com/news/culture/mens-knitting-groups-nyc',
    },
    {
      outlet: 'The Advocate',
      title: 'These Wikipedia editors are fighting to preserve queer history',
      href: 'https://www.advocate.com/news/culture/lgbtq-wikipedia-editor-conference-montreal',
    },
    {
      outlet: 'The Advocate',
      title: 'New York City giving HIV care supplies straight to communities',
      href: 'https://www.advocate.com/health/hiv/nyc-world-aids-day-initiatives',
    },
    {
      outlet: 'The Advocate',
      title: 'Interview archive tells the story of New York AIDS activism',
      href: 'https://www.advocate.com/news/culture/act-up-oral-history-project',
    },
  ];

  const loremParagraphs = [
    'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.',
    'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus consequat sem quis magna tincidunt, at fermentum erat consequat. Praesent sed ligula sit amet justo gravida tincidunt, vitae malesuada enim. Curabitur vel risus eu nibh eleifend tempor, et interdum massa lacinia.',
    'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla facilisi, sed posuere metus quis arcu tincidunt dignissim. Aliquam erat volutpat; integer pellentesque neque sed velit accumsan, vitae tristique nisl finibus. Morbi ullamcorper enim at libero suscipit, ut commodo ipsum vulputate.',
    'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Praesent faucibus nibh vel sapien feugiat, vitae vulputate velit aliquet. Suspendisse potenti; nam feugiat purus ac erat pulvinar, sit amet congue quam malesuada. Aenean blandit tortor eu tortor luctus, non tincidunt nunc fringilla.',
    'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec at tellus nec quam consequat interdum a non libero. Quisque tempor mauris vitae augue bibendum, in consectetur lorem vestibulum. Etiam dignissim nisl sed mi pharetra, vel pellentesque justo consequat, et porttitor erat vehicula.',
  ];
</script>

<svelte:head>
  <title>Audio Files Portfolio | Jack Walker</title>
  <meta
    name="description"
    content="A portfolio of my coursework in Audio Files, the upper-level audio course at the CUNY Craig Newmark Graduate School of Journalism."
  />
</svelte:head>

<StoryHeader
  headline="Jack Walker vs. Audio Files"
  accentText="Audio Files"
  subheadline="Reporting. Producing. Hosting. Mingling. I really did it all."
  byline="By <strong><a href='https://jackwalker.xyz'>Jack Walker</a></strong> | December TK, 2026"
  imageSrc="/photos/jack-crop-2.jpeg"
  imageAlt="Two people in a radio studio smile at the camera."
  imageCredit="Irene Adeline Milanez"
/>

<NarrativeRail align="wide" compact={true}>
  <ArticleBody>
    <p>
      Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod
      tempor incididunt ut labore et dolore magna aliqua.
    </p>
  </ArticleBody>
</NarrativeRail>

<section class="week-section">
  <div class="show-heading">
    <h3 class="section-header">Show 1</h3>
  </div>
  <AudioPlayer
    title="Tktk"
    imageSrc="/photos/home-care 2.JPG"
    imageAlt="Home care scene."
    imageCredit="Jack Walker"
  />
  <ArticleBody>
    <p><strong>Role:</strong> Reporter</p>
    {#each loremParagraphs as paragraph (paragraph)}
      <p>{paragraph}</p>
    {/each}
  </ArticleBody>
</section>

<section class="week-section">
  <div class="show-heading">
    <h3 class="section-header">Show 2</h3>
  </div>
  <AudioPlayer
    title="Tktk"
    imageSrc="/photos/care-rally 2.JPG"
    imageAlt="A care rally in progress."
    imageCredit="Jack Walker"
  />
  <ArticleBody>
    <p><strong>Role:</strong> Host and reporter</p>
    {#each loremParagraphs as paragraph (paragraph)}
      <p>{paragraph}</p>
    {/each}
  </ArticleBody>
  <VerticalVideoStack
    mediaTopOffset="0.5rem"
    videos={[
      {
        title: 'A chat about birding',
        src: '/videos/birding.mp4',
        cover: true,
        caption: 'Talking about BIRDS!',
        credit: 'Marianna Schultz',
      },
    ]}
  >
    <ArticleBody>
      <h3 class="section-header">Automating charts</h3>
      <p>
        The main focus of my internship was chart automation. My team wrote code
        that generated graphics with the latest figures from live-updating
        datasets. This helped reporters embed up-to-date charts into their
        stories with the press of a button.
      </p>
      <p>
        To do this, I wrote Python scripts that piped data into Datawrapper's
        API, generating charts for stock values, ETF sales, SPAC growth and more
        on demand. I also pulled API data to power several charts, like measles
        case numbers and CO2 readings collected at the Mauna Loa monitoring site
        in Hawai’i.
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
    </ArticleBody>
  </VerticalVideoStack>
</section>

<section class="week-section">
  <div class="show-heading">
    <h3 class="section-header">Show 3</h3>
  </div>
  <AudioPlayer
    title="Tktk"
    imageSrc="/photos/men-knit 2.JPG"
    imageAlt="Men gathered for a knitting group."
    imageCredit="Jack Walker"
  />
  <ArticleBody>
    <p><strong>Role:</strong> Producer and reporter</p>
    {#each loremParagraphs as paragraph (paragraph)}
      <p>{paragraph}</p>
    {/each}
  </ArticleBody>
</section>

<section class="week-section">
  <div class="show-heading">
    <h3 class="section-header">Show 4</h3>
  </div>
  <AudioPlayer
    title="Tktk"
    imageSrc="/photos/baby-globe 2.jpg"
    imageAlt="A baby beside a globe."
    imageCredit="Jack Walker"
  />
  <ArticleBody>
    <p><strong>Role:</strong> Reporter</p>
    {#each loremParagraphs as paragraph (paragraph)}
      <p>{paragraph}</p>
    {/each}
  </ArticleBody>
</section>

<section class="week-section">
  <div class="show-heading">
    <h3 class="section-header">Show 5</h3>
  </div>
  <AudioPlayer
    title="Tktk"
    imageSrc="/photos/girls-game 2.JPG"
    imageAlt="Girls at a game."
    imageCredit="Jack Walker"
  />
  <ArticleBody>
    <p><strong>Role:</strong> Associate Producer</p>
    {#each loremParagraphs as paragraph (paragraph)}
      <p>{paragraph}</p>
    {/each}
  </ArticleBody>
</section>

<section class="week-section">
  <div class="show-heading">
    <h3 class="section-header">Show 6</h3>
  </div>
  <AudioPlayer title="Tktk" imagePlaceholder={true} />
  <ArticleBody>
    <p><strong>Role:</strong> Producer and reporter</p>
    {#each loremParagraphs as paragraph (paragraph)}
      <p>{paragraph}</p>
    {/each}
  </ArticleBody>
</section>

<section class="summary-section">
  <ArticleBody>
    <h3 class="section-header">Summary</h3>
  </ArticleBody>
  <VerticalVideoStack
    mediaTopOffset="0.5rem"
    videos={[
      {
        title: 'Gender-affirming care rally',
        src: '/videos/trans-care.mp4',
        cover: true,
        caption: 'A rally for gender-affirming care.',
        credit: 'Jack Walker',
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
</section>

<div class="closing-image">
  <Image
    src="/photos/group-pic.jpg"
    alt="The Audio Files class gathered together."
    credit="Irene Adeline Milanez"
    size="full"
  />
</div>

<WorkSamplesGrid sectionTitle="More from me" items={sampleCards} />

<style lang="scss">
  .week-section {
    width: min(100% - (var(--spacing-md) * 2), var(--max-width-narrative));
    margin: var(--spacing-xl) auto;
  }

  .summary-section {
    width: min(100% - (var(--spacing-md) * 2), var(--max-width-narrative));
    margin: var(--spacing-xl) auto;
  }

  .week-section h3,
  .summary-section h3 {
    margin-bottom: var(--spacing-xs);
    color: var(--color-text);
    font-family: var(--font-sans);
    font-size: var(--font-size-3xl);
    font-weight: var(--font-weight-bold);
  }

  .show-heading h3 {
    margin-bottom: 0;
    color: #000000;
  }

  .closing-image {
    width: min(100% - (var(--spacing-md) * 2), var(--max-width-narrative));
    margin: var(--spacing-xl) auto;
  }

  :global(.work-samples) {
    margin-top: 4rem !important;
    margin-bottom: 4rem !important;
  }

  .week-section :global(.video-stack-rail),
  .summary-section :global(.video-stack-rail) {
    width: 100%;
  }
</style>
