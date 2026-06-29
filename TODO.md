# TODO - Handpicked stays search + language dropdown

## Step 1: Inspect existing hero search + handpicked filtering
- Update hero search bar dropdown(s): remove preference/checkin/checkout (if present)
- Ensure hero search submits only: Stay Type (all/villas/cottages), number of guests
- Ensure initial state shows all relevant villas/cottages before any search

## Step 2: Update FeaturedProperties filtering logic
- Ensure search uses heroSubmitted state
- When no search submitted: show all villas/cottages first (and any relevant stays as requested)
- After search: apply guestCount filter
- Map stay type dropdown to correct properties:
  - Villas: Bahari Dhow + Flamboyant
  - Resorts: Coral
  - Apartments: Enzi, Apple Mango, Mum's, Diani Pearl
  - Cottages: Coral (and any additional cottages if present)
- Ensure Enzi appears under Handpicked stays in Diani (and that the handpicked section never “hides” Enzi due to type mapping)


## Step 3: Remove Enzi from hero rotating/moving cards
- Update CAROUSEL_CARDS in src/app/App.tsx to remove Enzi

## Step 4: Add language dropdown next to WhatsApp in Navbar ✅
- Create language state (English, French, Dutch, German, Swahili)
- UI: dropdown adjacent/right of WhatsApp button
- (If i18n is not implemented) switch only UI label / placeholder for now

## Step 5: Verify build ✅
- Run typecheck/lint/build to ensure no TS errors


