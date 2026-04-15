# Testimonial Cards Component

A clean, responsive testimonial section built with pure HTML and CSS, designed for modern websites. This component showcases client feedback in an elegant card-based layout with hover animations and adaptive design.

## Features

- **Fully Responsive Design**: Adapts seamlessly across desktop, tablet, and mobile devices
- **Modern CSS Techniques**: Utilizes Flexbox and CSS Grid for flexible layouts
- **Card Variations**: Includes different card sizes and alignment styles for visual interest
- **Hover Effects**: Subtle animations including scale and shadow transitions
- **Accessibility**: Proper semantic HTML, alt text for images, and high contrast colors
- **Typography**: Integrated Google Fonts for professional appearance
- **No JavaScript Required**: Lightweight solution using only HTML and CSS

## Demo

![Testimonial Cards Demo](demo.gif)

*Watch the smooth hover animations and responsive behavior in action.*

## Installation

1. Download the project files:
   - `index.html`
   - `styles.css`

2. Place both files in your project directory.

## Usage

Simply include the HTML structure in your webpage and link the CSS file:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Website</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Your existing content -->

    <!-- Include the testimonial section -->
    <section class="testimonials">
        <h2>What Our Clients Say</h2>
        <div class="testimonials-grid">
            <!-- Testimonial cards go here -->
        </div>
    </section>

    <!-- Rest of your content -->
</body>
</html>
```

Customize the testimonial content by editing the HTML structure within the `.testimonials-grid` container.

## Customization

### Adding New Testimonials

Add new `<article class="testimonial-card">` elements inside the `.testimonials-grid` div:

```html
<article class="testimonial-card">
    <img src="path/to/avatar.jpg" alt="Client Name Avatar">
    <h3>Client Name</h3>
    <p class="role">Position, Company</p>
    <p class="testimonial-text">"Your testimonial text here."</p>
</article>
```

### Modifying Layout

- Use `large` class for cards that span multiple columns
- Use `centered` class for center-aligned cards
- Adjust grid columns in CSS media queries for different breakpoints

### Styling Changes

Edit `styles.css` to customize:
- Color scheme
- Font sizes and spacing
- Shadow and border radius values
- Animation durations

## Browser Support

- Chrome 60+
- Firefox 60+
- Safari 12+
- Edge 79+

## Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, Transitions)
- Google Fonts (Roboto)

## License

This project is open source and available under the MIT License.

## Contributing

Contributions are welcome. Please ensure any changes maintain the responsive design and accessibility standards.