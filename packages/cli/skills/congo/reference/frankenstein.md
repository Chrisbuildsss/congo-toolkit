# Congo Frankenstein

Build what the user asked for from the best parts of the Congo Library,
wherever they live. Use it when the request spans jobs no single app covers
well, or when the user wants parts of several apps combined. The goal is the
best combination, not the most apps: when one reference turns out to be
enough, use one.

## Find each part across the Library

Understand what the user is trying to accomplish and what the project
already provides; what it already does well is a part you don't need to
find. Work out the separate jobs inside the request, and search for each one
across every app, not inside one. Leave out `--source` so a search covers
every app, and use screen categories (`npx gocongo categories --json`, then
`--category <id>`), which group the same job across apps so you can see each
app's version side by side.

Search by purpose and behavior, not product names or screen titles: the same
job goes by different names in different products. Look past the obvious app
and industry; a strong implementation may belong to an app that otherwise
has little in common with the project. Don't stop at the first plausible
result, and don't assume everything has to come from the same app.

## Choose parts that work together

Judge each candidate on how well it does the job for this product's users,
from its screenshot and its live preview, where you can click through its
states. Note which candidates install on their own (their `next` starts with
`add`) and which are preview only, because that decides how you'll take
them.

Choose for the whole, not just each part. The best version of one part can
clash with the others in its layout, its flow or the data it expects, and a
set of parts that fit together can beat a set of individual winners. When the
user would be choosing between real alternatives, show them in the chat as
the Congo skill describes.

## Take each part at the right size

- A screen that installs on its own and fits: `add` it, read its guide
  (routes, `initialPath`, `onNavigate`, styles), and mount its page content
  inside the project's frame.
- One piece of a screen, or a screen marked "not yet installable on its own":
  read it with `inspect` or install it into a scratch folder outside the
  project, then rebuild that piece in the project's own code. Never `add` a
  preview-only screen, because that delivers the whole app.
- Without the user's Congo Library plan: rebuild each part from its
  screenshots and previews.

Keep the license and notice files of anything you bring in.
[Library commands](library.md) covers search, references, previews,
inspecting and installing source.

## Make the parts one product

The parts arrive as pieces of different products, each with its own frame,
navigation, styles, names and sample data. Make them one product: the
project's frame and navigation, one set of tokens, one name for each thing,
one shape for the data the parts share, so what the user creates in one part
shows up in the next, and one set of shared components instead of each app's
own. Connect the parts so the user moves through them as one flow. Where two
packages need different versions of the same library, keep the project's and
adapt the part. Adapt what you take to the product rather than making the
product conform to its sources, and where the Library has nothing suitable,
build what's missing.

## Use your judgment

Frankenstein is a way of building, not a separate planning exercise. Apply it
inside the work already underway, and scale the searching to the request.
Don't add plans, approvals or extra steps just because several references
are involved.

When you're done, use the combined result end to end, not only each part on
its own. Tell the user which parts came from which apps and screens, and what
you changed. When the work needs real data or services behind the interface,
use the [wire command](wire.md).
