<script>
import foto from '#lib/assets/images/over-mij.jpg?enhanced'
</script>

<main>
  <article>
    <header>
      <p>Over mij</p>
      <h1>Kezban Arslan</h1>
    </header>

    <figure>
        <enhanced:img src={foto} alt="some alt text" />
    </figure>

    <section>
      <p>
        Mijn naam is Kezban Arslan. Ik ben geboren en opgegroeid in Amsterdam en
        heb een achtergrond in kunstopleidingen en kunsttherapie. Mijn liefde
        voor kunst bracht mij in aanraking met verschillende traditionele
        kunstvormen.
      </p>
      <p>
        In 2016 ontdekte ik mijn passie voor filografie. Wat begon als een
        hobby, groeide uit tot een belangrijk onderdeel van mijn leven en
        kunstenaarschap. Om mij verder te verdiepen in deze bijzondere
        kunstvorm, volgde ik een opleiding bij ervaren vakmeesters in Bursa,
        Turkije.
      </p>
      <p>
        Naast filografie beoefen ik ook andere traditionele kunstvormen. In mijn
        werk komen vakmanschap, respect voor traditie en persoonlijke
        creativiteit samen. Met mijn kunst wil ik deze bijzondere ambachten
        levend houden en hun schoonheid met anderen delen.
      </p>
    </section>
  </article>
</main>

<style>
  main {
    background-color: var(--background-primary);

    article {
      display: grid;
      gap: var(--spacing-xl);
      max-width: 72rem;
      margin-inline: auto;
      padding: 1rem;
      color: var(--secondary);

      grid-template-areas:
        "header"
        "figure"
        "text";

      @media (min-width: 48rem) {
        grid-template-columns: 1fr 1fr;
        grid-template-areas:
          "header figure"
          "text   figure";
        grid-template-rows: auto 1fr;
        column-gap: var(--spacing-3xl);
        padding-inline: var(--spacing-2xl);
      }

      @media (min-width: 64rem) {
        grid-template-columns: 7fr 5fr;
        padding-block: calc(var(--spacing-3xl) * 1.5);
      }

      & > header {
        grid-area: header;
        align-self: end;

        & p {
          margin-block-end: var(--spacing-xs);
          font-size: var(--font-size-xs);
          letter-spacing: 0.15em;
          text-transform: uppercase;
          color: var(--primary);
        }

        & h1 {
          font-size: var(--font-size-xl);
          color: var(--navy);

          @media (min-width: 48rem) {
            font-size: calc(var(--font-size-xl) * 1.5);
          }
        }
      }

      & > figure {
        grid-area: figure;

        & img {
          display: block;
          width: 100%;
          height: auto;
          aspect-ratio: 4 / 5;
          object-fit: cover;
          border-radius: var(--border-radius-m);
          background-color: var(--secondary-background);

          @media (min-width: 48rem) {
            position: sticky;
            top: var(--spacing-2xl);
          }
        }
      }

      & > section {
        grid-area: text;
        display: grid;
        gap: var(--spacing-m);
        align-content: start;

        & p {
          font-size: var(--font-size-s);
          /* line-height: 1.7; */
          max-width: 60ch;

          @media (min-width: 48rem) {
            font-size: var(--font-size-m);
          }
        }

        & p:first-child {
          font-size: var(--font-size-m);
          color: var(--navy);

          @media (min-width: 48rem) {
            font-size: var(--font-size-l);
          }
        }
      }
    }
  }
</style>
