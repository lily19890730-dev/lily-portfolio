# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-page personal portfolio for "Lily", a buying manager (买手经理) specializing in intimate apparel and home goods. The site is in Chinese (zh-CN) with some English accents.

## Stack

No build tools, bundlers, or package managers — plain HTML/CSS/JS served directly from the filesystem. Open `index.html` in a browser to preview.

## Architecture

Three files, each with a clear responsibility:

- `index.html` — all content and page structure. Sections in order: nav, hero (`#about`), expertise (`#expertise`), operations (`#operations`), numbers (stats), contact (`#contact`), footer.
- `style.css` — all styling. Design tokens are CSS custom properties on `:root` (colors: `--cream`, `--ink`, `--gold`, etc.; fonts: `--font-display` Cormorant Garamond, `--font-body` DM Sans).
- `main.js` — three runtime behaviors: custom gold cursor with lag-follow ring, IntersectionObserver scroll-reveal (adds `.visible` to `.reveal` elements), and nav background blur on scroll past 60px.

## Design System

Colors are defined as CSS variables — always use them rather than raw hex values:
- Light theme: `--cream` background, `--ink` text, `--ink-light` secondary text
- Dark sections use `--dark` / `--dark-surface` backgrounds with `--white` text
- Accent: `--gold` (#C9A96E) and `--gold-light` for borders and highlights

Section layout pattern: `.section` > `.section-header` (number + title) > content grid/list. Dark sections add `.section-dark`; the stats section uses `.section-accent`.

Scroll-reveal: add class `reveal` to any new element that should animate in — `main.js` picks it up automatically via the existing `querySelectorAll` selector list (update that selector if adding new component types).
