# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a complete website implementation for **Food & Bev CFO**, a specialized accounting firm focused on restaurants, bars, and food service businesses. The project includes a fully functional marketing website with SEO strategy and content planning.

## Architecture & Structure

### Core Components

**Website Implementation**
- `index.html`: Complete single-page marketing website with responsive design using Tailwind CSS
- Includes hero section with rotating banner, service tiers, insights blog section, about section, and contact/location
- Uses Font Awesome icons and smooth scrolling navigation
- Three service tiers: Essential ($499/month), Premium ($999/month), Enterprise (custom pricing)

**SEO & Marketing Strategy**
- `SEO-STRATEGY.md`: Comprehensive SEO strategy targeting restaurant industry keywords and local markets
- Focus on stack-specific positioning (MarginEdge, 7shifts, QBO, NetSuite integrations)
- Programmatic content plan with POS integration guides and state-specific tax compliance pages
- 90-day content roadmap with keyword mapping and link building strategy

**Business Blueprint**
- `readme.md`: Complete business plan and positioning document for Food & Bev CFO
- Defines three service tiers with specific deliverables, SLAs, and pricing structures
- Target market: 1-50 location restaurants/bars with $1M-$50M revenue
- Core value proposition: "Restaurant-first accounting that turns your prime costs and cash flow into a competitive advantage"

## Key Business Context

**Target Market**: Restaurant owners, multi-unit operators, franchisees, food trucks transitioning to brick-and-mortar
**Service Area**: US (remote)
**Core Differentiators**: Restaurant-specific KPIs, POS integrations, weekly flash reporting, fractional CFO with scenario modeling

**Technology Stack**: 
- Frontend: Pure HTML5 with Tailwind CSS (via CDN)
- No build process or package management required
- External CDNs for styling and icons (Tailwind, Font Awesome)

## Content Strategy

The SEO strategy focuses on:
- **Primary Keywords**: restaurant CPA, restaurant accounting services, fractional CFO for restaurants
- **Integration Focus**: MarginEdge, 7shifts, QuickBooks Online, NetSuite
- **POS Systems**: Toast, Square, Lightspeed, Clover, Aloha, Micros, SpotOn, Revel, TouchBistro
- **Content Pillars**: Technical guides, state tax compliance, POS integration mapping, restaurant-specific financial analysis

## Development Notes

**No Traditional Development Stack**
- Static HTML website - no npm, build tools, or frameworks
- All dependencies loaded via CDN
- Direct file editing and deployment workflow
- Focus on content creation and SEO implementation over technical development

**Design Patterns**
- Mobile-first responsive design with Tailwind utilities
- Card-based layouts for services and content
- Orange brand color (#ea580c) with professional gray palette
- Smooth animations and hover effects for user engagement

## Important Implementation Details

- Website includes embedded Google Maps for Chicago location (placeholder address)
- Service pricing clearly displayed with tiered feature comparison
- Contact information and business hours prominently featured
- Newsletter signup form integrated into footer
- Social media links prepared for activation

This is primarily a marketing and content project rather than a traditional software development codebase. Focus should be on content optimization, SEO implementation, and conversion rate optimization rather than technical architecture.