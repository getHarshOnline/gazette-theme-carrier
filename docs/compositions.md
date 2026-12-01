# Composing Carrier pages

The [presentation package](../presentation.toml) declares the exact component and resource contract. The [world brief](../WORLD.md) records the accepted composition and its reasons. Base’s `docs/page-families.md`, `docs/reading.md`, `docs/listings-and-cards.md` and `docs/films-and-scenes.md` own the shared behavior.

The explicit `carrier/home.html` selector composes the film entrance and its colophon. Home's masthead shares its optical field; its complete menu takes over before the direct navigation collides. The final scene continues into a compact correspondence colophon. Reading retains a registered information rhythm, journey continuation or related choices, and a quieter ending. Destinations and their order come from the composing workspace.

An authored `directory` groups `directory-entry` sections for a bounded set of systems or offers. Supply one page heading and introduction, group headings, then a linked entry heading with its purpose and any material qualification. Wide layouts align names beside descriptions; handheld layouts keep each name, purpose and qualification together. Content owns the entries and their destinations. Generated editorial indexes continue to use the engine's listing contract.

`frame-passage` composes three `film-beat` sections with `film-still`, Base's `film-title` and `film-premise`, and two optional `film-card` invitations. Each `film-frames` group supplies all native-resolved frame links for one landscape or portrait variant and can select the compact rendition with `compact: true`. The composing owner binds `shared/film.mjs`; Base’s film contract in `docs/films-and-scenes.md` owns nonlinear playback, decoding, focus and preference behavior. The world owns composition, type, material and the ending. Products retain their complete separate directory.

Select Base's cinematic stylesheet, controller and optical-surface module alongside this adapter. The Home template resolves the inert grain image and the adapter places it in the scene. No-script views retain complete still groups; reduced motion removes travel and optical motion. [Design decisions](../WORLD.md#why-it-has-this-shape) explain the choices behind this composition.

## Service, practice and product pages

Authored template selectors keep these purposes separate: `carrier/services.html` selects Decision, `carrier/practice.html` an account in Sequence mode, and `carrier/product.html` Product. About uses Base’s shared About anatomy in `docs/page-families.md`: complete optical choices contain explicit primary actions. Authored opening, conclusion and narrative groups retain their own statement/explanation relationships on the shared field. Related destination cards inherit Base's enclosure, spacing and aligned actions. This world binds only their existing transmitting face and filter; the common recipe owns their opaque fallback.

`service-opening` keeps the page heading and lead in one reading path. Its optional `service-example` holds complete milestone definitions side by side at laptop width and above, then as complete title/explanation units below. The shared qualification follows the whole group across its full width, with centred text. A caption is optional and reserves no space when absent; no numbered progress, selection or automated transition is implied.

Base’s `process-path` uses shared `process-step` children. The enhancement opens one step at a time and can move its original media into the wide frame; narrow layouts return media to its step. Without scripts and in print, the complete ordered account remains. Optional autoplay is off by default. The earlier drawn connector and travelling trace are retired. The service ending uses the configured discovery address and workspace labels; no address means no invented enquiry link.

Project entrances use Base's `page-opening`; explanations use `project-explanation` and present availability uses `project-state`. Content supplies all claims and destinations. Base's service layout retains supplied fit and terms through authored account sections and questions. Its optional `service-fit` groups a heading, terms and conditions. `work-copy` keeps introductions, instructions, terms and conditions in the shared prose flow.

Base's `project-explanation` supplies the shared product explanation region, with complete Markdown headings, prose and semantic children and no arguments. Base owns its reading roles and spacing; the world inherits them rather than declaring another explanation wrapper. Content selects the form that explains the subject: an ordered `process-path` when the order matters, or a static comparison or relationship when it does not.

Base owns the optional comparison, connection and proof forms described in its `docs/page-families.md`, “Fit, terms and independently owned accounts.” `work-relation` keeps a reference beside two independently owned positions; `work-connections` and `work-connection` preserve origins and referring contexts; `work-proof` keeps supplied records with their explanations. A following `work-copy` of role `conditions` qualifies the complete account. Carrier supplies their warm stock, type and optical material; it does not define a second anatomy. These are static explanations, not an implied operating interface or workflow. Content keeps ownership, sources, qualifications and destinations explicit.

Ordered product explanations use Base's `process-path` with `process-step` children. The author supplies the path label and each step's Markdown body; stages retain their complete order without scripts.

Base's `work-proposal` supplies the shared eligible-choice/comparison/decision anatomy and reading roles. This world inherits that component and styles its native text comparison through the same optical plane as other functional controls. Authored directory components align names with summaries at wide widths and stack them in hand; title anchors retain native navigation.

## Collection bookmarks

Collection directories inherit Base’s bookmark composition in `docs/listings-and-cards.md`. This world supplies type, material and artwork; shared anatomy determines capacity and spacing.

## Primary-action feedback

Primary actions inherit Base's shared action states (hover, press, keyboard focus and disabled). This world's existing constant-ink signal-to-light face response explicitly retains its background transition and lift. Other inverse action pairs change colour together; reduced motion keeps the feedback without travel.

## Generated editorial indexes

Generated article listings inherit Base's compact `reading-list`: each entry keeps its linked title, supplied author attribution and publication date, and summary in one reading track. Base owns the anatomy, measure and responsive spacing; this world supplies its existing type and material roles. Missing metadata stays absent. Authored collection and sequence contents retain their `publication-index` forms, while explicitly selected collection directories keep their bookmark composition.

## Canonical project and service selectors

`carrier/product.html`, `carrier/product-listing.html` and `carrier/services.html` inherit Base's detail, directory and service compositions. The world selectors add the existing font declarations; Base owns their shared body roles and anatomy. Content owns introductions, demonstrations, status, destinations, questions and answers. The composing workspace selects the service composition only where actual offers are supplied; templates supply no copy or offers.

`carrier/product-guide.html` remains an article reading surface in Product mode, with its existing section guide. It does not acquire the product-detail body role.

## Shared frame and focus ownership

Home retains its scene foreground and localized contrast. Navigation and expanded directories keep their optical grounds; the full header does not supply another opaque strip.

Base owns keyboard-ring painting through `--focus-ring-color`, `--focus-ring-width` and `--focus-ring-offset`, with canonical focus-role fallbacks. A world binds expression values; the actual interactive target owns its contour. Clipped scrollports bind an inset offset. Native visible radios keep their own indication; only hidden choice inputs and explicit stretched links delegate to a visible owner. Selected/current/target states remain separate. See Base’s `docs/settings-and-states.md` and this world's [design decisions](../WORLD.md#why-it-has-this-shape).

Carrier binds `--control-radius` for its stable capsule contour. Native summaries retain that contour and padding while open or closed; primary, secondary and circular controls keep their explicit role geometry. Scene and frame contexts supply focus colour through shared bindings.

Functional optical shelves use Base's `optical.frame` and `optical.layer`. The shell passes its existing depth into the frame helper so its reflected edge and depth compose rather than overwrite one another. Scene cards, captions and navigation retain their supplied faces and opaque fallback beds through the same capability helper.

## Shared footer geometry

The colophon inherits Base's responsive footer grid, identity measure and destination grouping. Carrier supplies its existing dark material, ink and description face; local geometry does not change the shared columns, rows or peer spacing.

The authored account uses its source headings. Base retains a hidden document title when the body has no H1, so navigation and metadata keep the page identity.

Part of [gazette-theme-carrier](../README.md).

## Performance fixture

The film passage fixture selects Carrier’s frame-driven opening. Base measures forward and reverse scrolling and counts requests for the delivered canyon frames. The composing workspace chooses the served page and browser conditions. [Theme fixture](../fixtures/performance.json)
