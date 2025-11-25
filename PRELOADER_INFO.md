# Islamic Calligraphy Preloader

## What was created:

A beautiful preloader component featuring Islamic calligraphy (Bismillah) with SVG stroke animation.

## Features:

- **SVG Stroke Animation**: The calligraphy draws itself over 5.5 seconds
- **Islamic Maktab Color Scheme**: Warm beige/cream gradient background (#f5e6d3 → #e8d4b8 → #d4b896) with golden calligraphy (#c9a961)
- **Smooth Fade Out**: Automatically fades out after animation completes
- **Responsive**: Adapts to different screen sizes
- **Client-side**: Uses React hooks for state management

## Color Palette:

- Background: Warm beige gradient (perfect for Islamic maktab UI)
- Calligraphy: Golden/bronze (#c9a961)
- The colors evoke traditional Islamic manuscripts and architecture

## Files Created:

- `app/components/Preloader.tsx` - The preloader component
- Updated `app/page.tsx` - Added preloader to main page

## How it works:

1. Preloader displays on page load
2. SVG calligraphy animates with stroke-dasharray technique
3. After 5.5 seconds, component fades out and unmounts
4. Main content becomes visible

## To customize:

- Change duration: Modify the `setTimeout` value in `useEffect` (currently 5500ms)
- Change colors: Update the gradient and stroke colors in the style section
- Change animation speed: Adjust the animation duration in the CSS (currently 5.5s)
