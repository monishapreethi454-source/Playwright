# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: testing.spec.js >> locating the element
- Location: tests\testing.spec.js:2:5

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: page.goto: Test timeout of 30000ms exceeded.
Call log:
  - navigating to "https://www.myntra.com/", waiting until "load"

```

# Test source

```ts
  1 | import {test} from '@playwright/test';
  2 | test ('locating the element', async ({ page }) => {
> 3 |     await page.goto('https://www.myntra.com/');
    |                ^ Error: page.goto: Test timeout of 30000ms exceeded.
  4 |     await page.locator('#twotabsearchtextbox').fill('mobiles');
  5 |     await page.waitForTimeout(5000)
  6 | });
  7 | 
```