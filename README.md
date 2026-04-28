# Nano Banana Ecommerce Photo Skill 🍌📸

A specialized skill for the [Gemini CLI](https://github.com/google/gemini-cli) and other agentic workflows to help create high-quality, platform-compliant ecommerce product photos using Nano Banana.

## 🚀 Overview

This skill defines a set of guidelines and technical parameters specifically optimized for generating ecommerce photos. It helps users navigate the specific requirements of major marketplaces like **Amazon, Shopify, eBay, and Etsy** while leveraging the full power of Nano Banana's AI capabilities.

## 📦 Installation

To install this skill globally in your Gemini CLI or compatible agent:

```bash
npx skills add vipul510-web/nano-banana-ecommerce-skill -g
```

## 🛠 Features

- **Platform-Specific Specs:** Detailed requirements for Amazon (Main images, Pure White), Shopify, eBay, and Etsy.
- **Optimized Workflows:** Step-by-step guidance on resizing, aspect ratio adjustment, and style transfer.
- **API Parameter Presets:** Recommended settings for `resolution`, `aspect_ratio`, and `prompt` structure.
- **Quality Best Practices:** Expert advice on lighting, focus, and consistency for ecommerce catalogs.

## 📖 How to Use

Once installed, your agent will automatically reference these guidelines when you ask to create or edit photos for ecommerce purposes.

### Example Prompting
When using this skill, you can ask your agent:
> "Help me prepare this product image for an Amazon Main Image using Nano Banana."

The agent will then apply the following (based on the skill's guidelines):
- Set `aspect_ratio` to `1:1`.
- Set `resolution` to `2K`.
- Apply a `prompt` for a pure white background and professional lighting.
- Ensure the output is in `jpg` format.

## 📜 License

MIT
