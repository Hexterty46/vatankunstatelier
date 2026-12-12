<script>
    import image from '#lib/assets/images/Atelier.jpeg?enhanced'
</script>

<main>
  <article>
    <header>
      <p>Het Atelier</p>
      <h1>Hier ontstaat het allemaal</h1>
    </header>

    <figure>
        <enhanced:img src={image} alt="fdf">
    </figure>

    <section>
      <p>
        In mijn atelier komen ideeën, materialen en vakmanschap samen. Met
        aandacht voor detail en liefde voor het ambacht maak ik ieder werk met
        de hand.
      </p>
      <p>
        Van het eerste idee tot het uiteindelijke resultaat: ik neem je graag
        mee in het proces. Want juist in het atelier zit het verhaal achter
        ieder uniek stuk.
      </p>
    </section>
  </article>
</main>

<style>
  header {
    p {
      margin-block-end: var(--spacing-xs);
      font-size: var(--font-size-xs);
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--primary);
    }
  }

  article {
    display: grid;
    gap: var(--spacing-xl);
    max-width: 72rem;
    margin-inline: auto;
    padding: var(--spacing-3xl) var(--spacing-m);
    color: var(--secondary);

    grid-template-areas:
      "header"
      "figure"
      "text";

    @media (min-width: 48rem) {
      grid-template-columns: 1fr 1fr;
      grid-template-areas:
        "figure header"
        "figure text";
      grid-template-rows: auto 1fr;
      column-gap: var(--spacing-3xl);
      padding-inline: var(--spacing-2xl);
    }

    @media (min-width: 64rem) {
      grid-template-columns: 6fr 5fr;
      padding-block: calc(var(--spacing-3xl) * 1.5);
    }

    & > header {
      grid-area: header;
      align-self: end;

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
        aspect-ratio: 4 / 3;
        object-fit: cover;
        border-radius: var(--border-radius-m);
        background-color: var(--secondary-background);

        @media (min-width: 48rem) {
          aspect-ratio: 4 / 5;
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
        max-width: 60ch;
        font-size: var(--font-size-s);
        line-height: 1.7;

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
</style>
