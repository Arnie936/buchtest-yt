# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a German-language book about bodybuilding nutrition ("Bodybuilding-Ernaehrung"), written entirely in Markdown. It targets beginners and covers ~100 pages across 18 chapters.

## Structure

All book content lives in `buch/`. Each chapter is a standalone Markdown file numbered `00` through `17`, plus `INHALTSVERZEICHNIS.md` (table of contents).

- **Teil 1 (00-06):** Fundamentals — macronutrients (protein, carbs, fat), calories, energy balance, nutrient timing
- **Teil 2 (07-09):** Micronutrients — vitamins, minerals, hydration
- **Teil 3 (10-13):** Diet approaches — keto, paleo, intermittent fasting, carb backloading
- **Teil 4 (14-17):** Practical — supplements, meal plans, recipes, conclusion

## Conventions

- Language: German throughout. Use Umlaute as `ae`, `oe`, `ue` in filenames but proper Umlaute (ä, ö, ü) in content.
- Headings: `##` for chapter titles, `###` for sections, `####` for subsections.
- Chapters cross-reference each other (e.g., "Mehr dazu in Kapitel X").
- Nutritional data uses standard metric units (g, kcal, ml). Macro calculations use: protein = 4 kcal/g, carbs = 4 kcal/g, fat = 9 kcal/g.
- Meal plans in Chapter 15 must have macros that add up correctly to the stated daily totals.
- Tone: beginner-friendly, scientifically grounded, no emojis.
- Use tables and bullet points for data-dense content.
