# Nutrition Filtering System for Shopify

A simple and elegant nutrition-based filtering system for Shopify collection pages that helps customers find products based on their nutritional needs.

## What This Does

This system adds nutrition-based filtering to your Shopify store, allowing customers to:

- **Filter products** by calories, protein, fat, and carbohydrates
- **Sort products** by nutritional values (high to low, low to high)
- **View detailed nutrition information** for each product
- **See ingredients and allergen information** in an easy-to-read format

## How It Works

The system reads nutrition data from your product metafields and creates an interactive filter interface that appears on collection pages. Customers can set their preferences using simple sliders and dropdown menus.

## What You Get

### 1. Collection Page Filters
- Clean tabbed interface with "Filter By" and "Sort By" options
- Range sliders for setting minimum/maximum nutrition values
- Sort options for all major nutrients
- Real-time filtering with product count updates
- "Clear All Filters" button to reset everything

### 2. Product Page Nutrition Display
- Accordion-style nutrition information panel
- Detailed nutrition table with per-serving and per-100g values
- Ingredients list with proper formatting
- Allergen information clearly displayed

## Files Included

- `snippets/collection-nutrition-filters.liquid` - The main filtering interface
- `snippets/product-nutritional-information.liquid` - Product page nutrition display
- `sections/main-collection-product-grid.liquid` - Modified to include filters
- `sections/main-product.liquid` - Modified to show nutrition info

## Setting Up Your Products

To use this system, your products need these metafields:

### Required Metafields
1. **Nutritional Information** (`custom.nutritional_information_panel`)
   - Type: JSON
   - Contains serving size and nutrient data

2. **Ingredients** (`custom.ingredients`) 
   - Type: Rich text
   - Product ingredient list

3. **Allergens** (`custom.allergens`)
   - Type: Rich text  
   - Allergen warnings and information

### Sample Nutrition Data Format
```json
{
  "serving_size": "100g",
  "nutrients": [
    {
      "name": "Energy",
      "per_serving": "150kcal", 
      "per_100g": "150kcal"
    },
    {
      "name": "Protein",
      "per_serving": "12g",
      "per_100g": "12g"
    }
  ]
}
```

## Installation

1. Add the snippet files to your theme's `snippets` folder
2. Include the nutrition filters on your collection template:
   ```liquid
   {% render 'collection-nutrition-filters' %}
   ```
3. Add nutrition info to your product template:
   ```liquid
   {% render 'product-nutritional-information' %}
   ```
4. Set up the required metafields in your Shopify admin
5. Add nutrition data to your products

## Features

### Smart Filtering
- Automatically handles different nutrition data formats
- Converts kJ to calories when needed
- Works with products that don't have nutrition data
- Remembers filter settings while browsing

### Mobile Friendly
- Responsive design that works on all devices
- Touch-friendly controls
- Optimized layout for small screens

### Performance Optimized
- Uses Shopify's native Liquid templating
- Minimal JavaScript for fast loading
- Efficient DOM manipulation

## Browser Support

Works in all modern browsers including:
- Chrome, Firefox, Safari, Edge
- Mobile browsers on iOS and Android

## Customization

The system is built to be easily customizable:
- Modify filter ranges by editing the HTML input attributes
- Change styling by updating the CSS sections
- Add new nutrition categories by extending the JavaScript

## Support

This system is designed to work with Shopify's Dawn theme but can be adapted for other themes with minimal modifications.
