# HARVESTIQ AI — Core Requirements
1. **Authentication Gate**: First-screen Login/Registration/Reset/Google OAuth + prominent Demo Account Explorer with protected dashboard routes.
2. **Global Location Hierarchy**: Worldwide -> Continent (6) -> Country (195) -> State/Province/Division -> Market. Default initial country: Bangladesh.
3. **Localization & Units**: 28 UI languages auto-synced with country selection (with manual override), 25 currencies (Demo FX), and 4 units (`kg`, `MT`, `lb`, `bu`).
4. **Market Opportunity & Profitability Engine**: Rank markets strictly by Estimated Net Proceeds (`Gross Revenue - Freight - Market Fees - Other Costs`), never selling price alone.
5. **Transport Cost Estimator**: Haversine road-adjusted distance, vehicle capacities, loading/packaging, and cost per kg/tonne.
6. **AI Market Assistant**: Intent-classified, context-aware assistant supporting English, Bangla, Thai, and global market queries via backend Gemini API (no frontend keys).
7. **Theme System**: Full Forest Dark Mode and High-Contrast Light Mode across sidebar, header, and main content, with right-side toggle.
