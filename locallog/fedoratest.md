```bash
yarn run v1.22.22
$ ng test --watch=false
❯ Building...
✔ Building...
Application bundle generation complete. [5.154 seconds] - 2026-11-28T16:20:59.669Z


[1m[30m[46m RUN [49m[39m[22m [36mv4.1.9 [39m[90m/home/kushal/src/angular/angulareighteen.github.io[39m

 [31m❯[39m [30m[43m angulareighteen [49m[39m src/app/app.component.spec.ts [2m([22m[2m5 tests[22m[2m | [22m[31m5 failed[39m[2m)[22m[33m 1432[2mms[22m[39m
[31m     [31m×[31m creates the root component[39m[33m 723[2mms[22m[39m
[31m     [31m×[31m fetches and caches IP information when none is stored[39m[33m 566[2mms[22m[39m
[31m     [31m×[31m does not fetch IP information when it is already cached[39m[32m 130[2mms[22m[39m
[31m     [31m×[31m renders the global navigation on a normal route[39m[32m 2[2mms[22m[39m
[31m     [31m×[31m hides the global navigation on a chromeless route[39m[32m 1[2mms[22m[39m
 [31m❯[39m [30m[43m angulareighteen [49m[39m src/app/navigation/nav.component.spec.ts [2m([22m[2m4 tests[22m[2m | [22m[31m1 failed[39m[2m)[22m[33m 19858[2mms[22m[39m
[31m     [31m×[31m creates[39m[33m 19212[2mms[22m[39m
     [32m✓[39m renders a direct link for a link item[32m 105[2mms[22m[39m
     [32m✓[39m renders exactly one trigger button for a group item[32m 138[2mms[22m[39m
     [33m[2m✓[22m[39m does not render group children until the menu is opened [33m 391[2mms[22m[39m
 [32m✓[39m [30m[43m angulareighteen [49m[39m src/app/key-industries/key-industries.component.spec.ts [2m([22m[2m1 test[22m[2m)[22m[32m 54[2mms[22m[39m
 [32m✓[39m [30m[43m angulareighteen [49m[39m src/app/navigation/navigation.service.spec.ts [2m([22m[2m3 tests[22m[2m)[22m[32m 74[2mms[22m[39m
 [32m✓[39m [30m[43m angulareighteen [49m[39m src/app/home/home.component.spec.ts [2m([22m[2m5 tests[22m[2m)[22m[33m 613[2mms[22m[39m
     [33m[2m✓[22m[39m should create [33m 362[2mms[22m[39m
 [32m✓[39m [30m[43m angulareighteen [49m[39m src/app/news/news.component.spec.ts [2m([22m[2m1 test[22m[2m)[22m[32m 91[2mms[22m[39m
 [32m✓[39m [30m[43m angulareighteen [49m[39m src/app/loading/loading.component.spec.ts [2m([22m[2m1 test[22m[2m)[22m[32m 57[2mms[22m[39m
 [32m✓[39m [30m[43m angulareighteen [49m[39m src/app/playground/playground.component.spec.ts [2m([22m[2m3 tests[22m[2m)[22m[32m 41[2mms[22m[39m
 [32m✓[39m [30m[43m angulareighteen [49m[39m src/app/honeynut-cheerios.service.spec.ts [2m([22m[2m1 test[22m[2m)[22m[32m 10[2mms[22m[39m
 [32m✓[39m [30m[43m angulareighteen [49m[39m src/app/loading.service.spec.ts [2m([22m[2m4 tests[22m[2m)[22m[32m 52[2mms[22m[39m
 [32m✓[39m [30m[43m angulareighteen [49m[39m src/app/handle-unrecoverable-state.service.spec.ts [2m([22m[2m2 tests[22m[2m)[22m[32m 45[2mms[22m[39m
 [32m✓[39m [30m[43m angulareighteen [49m[39m src/app/loader-io/loader-io.component.spec.ts [2m([22m[2m1 test[22m[2m)[22m[32m 57[2mms[22m[39m
 [32m✓[39m [30m[43m angulareighteen [49m[39m src/app/ipinfo.service.spec.ts [2m([22m[2m1 test[22m[2m)[22m[32m 11[2mms[22m[39m
 [32m✓[39m [30m[43m angulareighteen [49m[39m src/app/news.service.spec.ts [2m([22m[2m1 test[22m[2m)[22m[32m 24[2mms[22m[39m
 [32m✓[39m [30m[43m angulareighteen [49m[39m src/app/quiz.service.spec.ts [2m([22m[2m1 test[22m[2m)[22m[32m 5[2mms[22m[39m
 [32m✓[39m [30m[43m angulareighteen [49m[39m src/app/prompt-update.service.spec.ts [2m([22m[2m1 test[22m[2m)[22m[32m 5[2mms[22m[39m
 [31m❯[39m [30m[43m angulareighteen [49m[39m src/app/quiz/quiz.component.spec.ts [2m([22m[2m7 tests[22m[2m | [22m[31m1 failed[39m[2m)[22m[33m 20996[2mms[22m[39m
[31m     [31m×[31m creates and loads the quiz for the routed subject[39m[33m 19103[2mms[22m[39m
     [33m[2m✓[22m[39m starts at a score of zero [33m 686[2mms[22m[39m
     [32m✓[39m reaches 100% once every question is answered correctly[32m 266[2mms[22m[39m
     [32m✓[39m counts only the latest answer for a given question[32m 294[2mms[22m[39m
     [33m[2m✓[22m[39m renders the quiz title (uppercased) and description [33m 409[2mms[22m[39m
     [32m✓[39m keeps the score at zero and notifies on a wrong answer[32m 137[2mms[22m[39m
     [32m✓[39m does not render its own toolbar (navigation is global)[32m 94[2mms[22m[39m

[2m Test Files [22m [1m[31m3 failed[39m[22m[2m | [22m[1m[32m14 passed[39m[22m[90m (17)[39m
[2m      Tests [22m [1m[31m7 failed[39m[22m[2m | [22m[1m[32m35 passed[39m[22m[90m (42)[39m
[2m   Start at [22m 11:21:00
[2m   Duration [22m 27.49s[2m (transform 2.36s, setup 4.76s, import 6.45s, tests 43.43s, environment 45.85s)[22m

info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
```
