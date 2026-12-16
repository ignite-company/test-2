# Ignite Co. · Test 2: Direct booking funnel

A standalone duplicate of the current `bath-kitchen-funnel` landing page, with the same hero, branding, availability display, proof image carousel, logo marquee, FAQ and footer. The quiz and its original CRM lead endpoint are not included.

## Connect the new calendar before advertising

1. Create the new GoHighLevel calendar with its own scheduling options and booking form.
2. Paste the calendar's public HTTPS booking-widget URL into `booking-config.js`. For a standard `/widget/booking/<calendar-id>` URL, the ID is inferred automatically; otherwise supply the exact calendar ID.
3. Import this GitHub repository into Vercel as a static project. No framework, build command or environment variables are required.
4. Verify both CTA buttons, the new calendar's form and a real test booking before sending traffic. The original calendar is intentionally not connected.
5. The original Google Analytics and three base Meta PageView pixels are retained. No quiz Lead conversion is fired. The `Schedule` event fires once per page after an exact matching HighLevel confirmation; the configured Schedule pixel defaults to the source funnel's existing booking pixel. Review this setting and test the event before optimizing the ads for it. External fallback bookings need conversion tracking on the booking page itself.

Use `?ignite_test=1` to disable the live calendar and conversion tracking while checking layout and the CTA. Until the new URL is provided, clicking a booking button displays a configuration-pending notice, not the old calendar.

Availability is copied into `territory-data/availability.json` as a separate snapshot; update it to keep availability accurate across both funnels.
