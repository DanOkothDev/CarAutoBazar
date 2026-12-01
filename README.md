# Auto Bazar Site Setup

The existing beach-resort template has been retitled for a car auto bazaar. The layout is retained, and the CSS constrains and crops the vehicle photos to their intended slots so oversized uploads do not overflow. The new image references are ready for your photos.

## Images to upload

Upload **15 image files total** into the existing `images` folder: **14 car photos and 1 logo image**. Use these exact lowercase filenames. The dimensions below are the display sizes; the CSS scales and crops larger images to fit. For best results, prepare images at these sizes and aspect ratios.

| Filename | Dimensions (px) | What to use |
| --- | ---: | --- |
| `autobazar-logo.png` | 118 x 112 | Your Auto Bazar logo |
| `showroom-hero.jpg` | 852 x 425 | Wide hero photo of a car or your showroom |
| `promo-cars.jpg` | 285 x 144 | Photo promoting cars for sale |
| `promo-categories.jpg` | 285 x 144 | Photo showing a mix of vehicle types |
| `promo-featured.jpg` | 285 x 144 | Photo promoting featured vehicles |
| `vehicle-sedan.jpg` | 398 x 287 | Sedan listing photo |
| `vehicle-suv.jpg` | 398 x 287 | SUV listing photo |
| `vehicle-hatchback.jpg` | 398 x 287 | Hatchback listing photo |
| `category-sedans.jpg` | 398 x 287 | Sedan category photo |
| `category-suvs.jpg` | 398 x 287 | SUV category photo |
| `category-trucks.jpg` | 398 x 287 | Truck category photo |
| `featured-sedans.jpg` | 780 x 169 | Wide sedan banner photo |
| `featured-suvs.jpg` | 780 x 169 | Wide SUV banner photo |
| `featured-premium.jpg` | 780 x 169 | Wide premium-car banner photo |
| `news-car-care.jpg` | 558 x 287 | Photo of a car inspection or car care |

Keep the `.jpg` and `.png` extensions exactly as listed. Place the files directly in `images` (not in a new subfolder). The image references are already in the HTML, so no code changes are needed after copying the files. Until then, those new image slots will not show their intended photos.

## Before publishing

1. Add your actual showroom address, business phone number, and business email address in `contact.html`, replacing the three `Please add...` / `Contact us to confirm...` prompts.
2. Replace any general vehicle descriptions with your real inventory details, prices, and availability. The current copy does not promise specific stock or prices.
3. Open `index.html` in a browser and check the pages and images. Confirm the contact information is correct.

The image files used for the template's backgrounds, buttons, and other decorative elements are separate from the 15 files above; leave those existing files in place.
