# Softonix AI Artifacts
Collection of AI Artifacts made with love at Softonix

## How to contribute

1. Create a new branch from `main`
2. Add your skill to the relevant collection direction (`ui-ux`, `workflow`)
3. Update this README with a link to your skill
4. Commit with prefix `[directory] message`
5. Create a pull request

## Skills Collection

### Do-work skill

*The Problem.* Main topic of this skill is to help you create a full-cycle development process from planning to feedback loops. It may work with already made plan, just type `/do-work {{ your plan referece }}`.

*Feedback loop is crucial part here.* If your agent doesn't know what is wrong, it will generate incorrect ouput and you will never setup autonomous workflow.

### Generate design docs skill

*The Problem.* Main topic of this skill is to help you generate design documentation from codebase. Design documentation is helpful in 2 ways:

1. Setup Claude Code design system based on design documentation
2. Create `/design-implementation` skill that will help you build correct UI based on your components / typography / tailwind classes / design system without need of exploration every time.

### Generate test cases skill

*The Problem.* Main topic of this skill is to turn the changes on your current branch into a ready-to-use manual QA plan. Run `/generate-test-cases` and it derives test cases from the branch diff (committed + uncommitted), cross-checks them against any PRD in `prd/`, and writes a self-contained HTML file to `prd/[branch-name]-test.html`. Each case covers happy path, edge cases, negative, and security scenarios, with steps, expected results, and pass/fail checkboxes whose state persists in `localStorage`.

*Pairs with Playwright MCP to automate testing.* The generated test cases are written from a QA perspective with concrete steps and observable expected results — exactly the input an agent needs to drive a browser. Hand the HTML file to Claude alongside the [Playwright MCP](https://github.com/microsoft/playwright-mcp) server and it can execute each case end to end, then report back which ones passed or failed.


