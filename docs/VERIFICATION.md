# Verification of the November website update

Date: 26 November 2026. Target: IRSg-ARG/irsg-arg.github.io, organization root https://irsg-arg.github.io/ with base path /.

## Build and content checks

Both the root build and the /path-check subpath build pass scripts/check.mjs: 29 HTML documents, 1,495 internal links/assets/anchors, 59 exact citation exports plus six archive listings, 47 supervision records and 101 source-attributed media records. The static output is approximately 129.62 MiB. All 23 project pages, the research index, platforms page, students and publications remain linked and included in the sitemap.

The checker verifies all source-file hashes, image alt text, one H1 per page, ARIA references, native video controls, no autoplay, preload none and explicit simulation/concept labels. It also checks mixed simulation/outdoor labels, the four changed primary-media selections, the paired planning images, institutional artwork on every page and Meysam's final position and appointment on every project people section. The publication and supervision registries are byte-unchanged from the preceding release; bibliography author order and citation fields remain exact.

## New source assets and scientific attribution

U06 and U07 are the original IRSg and ISR logo files. They appear beside Técnico in the homepage affiliation row and in each footer, without cropping the artwork. U08 is the author's original 35.968-second marginal-gain MP4, with a genuine extracted poster frame. It is labelled simulation and outdoor UAV experiments. U09 and U10 are the original test-site/platform and map images for the LiDAR-inertial project. Original copied bytes and source digests are registered. The complete S11 presentation was not re-extracted.

The LiDAR page highlights John Lewis Devassy's onboard mapping video and credits him directly. Its former explanatory illustration is no longer selected. The author's 26 November clarification assigns approximately 62% lower mean pose error and approximately 4% additional computation against FAST-LIO2 to the Quinta do Peru outdoor evaluation. The proposed map is explicitly left and FAST-LIO2 right. Private source references record that this clarification supersedes the earlier brief's attribution question.

The trimodal design animation is now primary, with ground and flight tests below. The energy-aware search page places planning inputs and computed five-UAV paths together at the top. Public prose and alt text across the project pages were reviewed to remove slide numbers, inventory bookkeeping and unnecessary exclusions while preserving experimental, simulation, concept and benchmark contexts. Private provenance and unresolved scientific questions remain in the source records and review documents.

## Browser checks

The new layouts were reviewed at desktop widths 1280 and 1920, and mobile widths 390 and 320. The three original logos load and fit the affiliation row; the narrowest screen wraps them without document overflow. The planning figures share a desktop row and stack in a single column on mobile. The LiDAR test-site image and left/right map comparison retain complete framing and readable captions. Project section navigation scrolls within its own container on narrow screens.

Observed video playback advanced beyond nine seconds for the marginal-gain video (duration 35.968 seconds), five seconds for John's mapping video (44.375 seconds), and seven seconds for the trimodal design animation (18.958 seconds), with no media errors. The first two reached readyState 4. The trimodal lower video sources are the ground tests followed by the former main flight tests. The representative project people section ends with Meysam Basiri / Tenured Researcher, ISR while its publication author line retains the original order. Temporary viewport overrides were reset after review.

## Delivery checks

GitHub Actions and complete hosted-file checks are recorded after publication in the delivery report. Hosted verification compares all public text and image files with the prepared output, checks first-1,024-byte ranges, MIME types and total lengths for every video, and verifies the custom 404 at an unknown nested URL. Live browser screenshots are retained with the delivery package. These checks verify the website implementation and supplied source mapping, rather than independently repeating the research experiments.

## Subsequent recovery, landing and subtitle update

The author supplied U11 drops.mp4 and U12 mobile landing.mp4. Both original H.264/AAC MP4 files are copied unchanged and hash-verified; posters are genuine frames at 10 and 11 seconds. The graph-policy page highlights its existing parallel Isaac Gym training simulation, labelled simulation, and pairs normal tracking with the new recovery montage below. The former recovery clip is no longer selected on the page. Published recovery counts and conditions remain unchanged. The moving-platform page now highlights the real solar-farm landing demonstration with a hardware label.

Browser review observed the training simulation completing its 5.875-second duration, the new recovery video playing beyond 8 seconds of 16.448 seconds and the landing video beyond 10 seconds of 13.781 seconds, without media errors. The two new clips reached readyState 4. The hardware pair shares a row at desktop width 1280 and stacks at mobile width 390 with no document overflow. The sitewide subtitle reads MULTI DRONE SYSTEMS · ISR-LISBOA · IRSg. At width 320 its subtitle wraps within the branding, leaving Menu beside it. Temporary viewport overrides are reset after review.
