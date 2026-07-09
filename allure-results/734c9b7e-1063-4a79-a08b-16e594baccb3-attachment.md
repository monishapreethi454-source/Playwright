# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: file.spec.js >> playwright common locators & inbuilt locators
- Location: tests\file.spec.js:2:5

# Error details

```
TypeError: page.locators is not a function
```

# Page snapshot

```yaml
- generic [ref=e2]:
  - generic [ref=e3]:
    - heading "Click the button below to continue shopping" [level=4] [ref=e9]
    - button "Continue shopping" [ref=e18] [cursor=pointer]
  - generic [ref=e21]:
    - link "Conditions of Use & Sale" [ref=e22] [cursor=pointer]:
      - /url: https://www.amazon.in/gp/help/customer/display.html/ref=footer_cou?ie=UTF8&nodeId=200545940
    - link "Privacy Notice" [ref=e23] [cursor=pointer]:
      - /url: https://www.amazon.in/gp/help/customer/display.html/ref=footer_privacy?ie=UTF8&nodeId=200534380
  - generic [ref=e24]: © 1996-2025, Amazon.com, Inc. or its affiliates
```

# Test source

```ts
  1 | import {test} from '@playwright/test';
  2 | test('playwright common locators & inbuilt locators',async({page})=> {
  3 | 
  4 |     await page.goto ('https://www.amazon.in');
> 5 |     await page.locators('input#twotabsearchtextbox').fill('mobiles');
    |                ^ TypeError: page.locators is not a function
  6 |     await page.waitForTimeout(4000);
  7 | });
  8 | 
  9 | 
```