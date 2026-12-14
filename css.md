#### look at Journey.html and list the css styles that are not in the body  

<thinking-content-7bbeb8e1441453ad999a0bbba8a46d4b>

The user asks: "look at Journey.html and list the css styles that are not in the body" — meaning list CSS class selectors defined in the <style> block that are not used anywhere in the body markup.

No code changes needed; just analysis. Let me carefully go through the CSS selectors and check usage in the body.

Let me list all CSS rules/selectors in the style block:

1. `@font-face` "NMS Glyphs" — used by `.gl`, `span`, `.disabled`
2. `h2` — used (`<h2>Journey System Summary</h2>`)
3. `body` — used
4. `table` — used
5. `td` — used
6. `div` — used
7. `img` — used
8. `.poi` — used
9. `.bio` — search body for "bio"... I don't see class="bio" anywhere. Not used.
10. `.cc` — search for "cc" class... not present. Not used.
11. `.badge` — search for class="badge"... not present. Not used.
12. `.mw` — not present. Not used.
13. `.bq` — not present. Not used.
14. `del` — not present in body. Not used.
15. `blockquote` — used (`<blockquote>Collect a reality glitch</blockquote>`)
16. `button` — the button is commented out: `<!--button>Collapse All</button-->`. So `button` element is not in the body (only in a comment). Hmm — technically not present in rendered body. I should note it.
17. `.gl` — used (`<div class=gl>`)
18. `span` — is there any `<span>` in body? Let me search... I don't see any span tags. Not used.
19. `.k` — "NMS Kerned" — not present. Not used.
20. `.disabled` — not present. Not used.
21. `.dot` — not present (only `.dox` used). Not used.
22. `.dox` — used
23. `.fl td::first-letter` — `.fl` not present. Not used.
24. `.c` — used (`<div class=c>`)
25. `.s, .p` — used (`class="s"`, `class="p"`)
26. `.sy` — used
27. `.pl` — used
28. `a` — used
29. `a[type="button"]` — used (`<a type="button" href="javascript:toggle_trade_routes()">`)
30. `.tbl` — not present. Not used.
31. `.pg` — not present. Not used.
32. `#sum` — used (`<table id=sum>`)
33. `.r` — not present. Not used.
34. `.pu` — not present. Not used.
35. `.tc,.ib,.scp` — used
36. `.bc` — used
37. `.ab` — not present. Not used.
38. `.ac` — used in JS-generated content (`<a class="ac" ...>`). It's used dynamically in JS, not in static body markup. Note it.
39. `.at` — used in JS-generated content too.
40. `.tc div, .content div` — `.tc` used; `.content` used (`<div id="id02" class="content">`)
41. `.sca` — used
42. `.scx` — not present. Not used.
43. `.scy` — not present. Not used.
44. `.sms` — not present. Not used.
45. `.scr` — not present. Not used.
46. `.scg` — not present. Not used.
47. `.scb` — not present. Not used.
48. `.sct` — not present. Not used.
49. `.scp` — used (`<div class="scp" id="_s041">Banned Weapons</div>`)
50. `i` comment — commented out
51. `.bdr` — not present. Not used.
52. `.px` — used (`class='poi px'`)
53. `.tgb` — not present. Not used.
54. `.bl` — used (`class='poi bl'`)
55. `.tcb` — not present. Not used.
56. `.tgg` — used (`class="dox tgg"`)
57. `.tcc` — not present. Not used.
58. `.gr` — used (`class='poi gr'`)
59. `.tr` — not present. Not used.
60. `.tgr` — used (`class="dox tgr"`)
61. `.tcs` — used
62. `.bh` — not present. Not used.
63. `.rd` — used (`class="poi rd"`)
64. `.yl` — used
65. `.tgy` — not present. Not used.
66. `.br` — not present. Not used.
67. `.co` — used (`class="poi co"`)
68. `.tca` — used
69. `.tcx` — used
70. `.on` — not present. Not used.
71. `.bca` — not present. Not used.
72. `.tcs,.tca,.tcb,.tcc,.tcx {margin-right:2px;}` — tcb, tcc not used.
73. `#option1` — not present. Not used.
74. `#option2` — not present. Not used.
75. `.modal` — used (`class="modal"`)
76. `.modal img` — used
77. `#id01` — used
78. `#id02` — used
79. `#al tr:nth-child(1) td` — `#al` created dynamically in JS. Used dynamically.
80. `#al` — dynamic
81. `#container` — used
82. `.content` — used
83. media query `.content` — used
84. `.trc` — used (`<div class="trc" id="Trade_Routes">`)
85. `.ic` — used
86. `.tr1` — used
87. `.trx,.trr` — used
88. `.trr img`, `.trr b` — used
89. `h3` — is there an `<h3>` in body? I don't see one. Not used.
90. `.trn` — used
91. `.trt` — used
92. `.tre` — used
93. `.trk` — used
94. `.not` — used (`<a class="not" href=...>`)
95. `.now` — used

Also classes used in body but not defined in CSS: `try`, `trb`, `trp` (in trade routes: `<div class="trn try">`, `<div class="trn trb">`, `<a class="tre trp">`). Those are undefined — worth mentioning as a bonus.

Also `class="ac"` and `class="at"` are defined and used only in JS-generated markup.

Let me double-check a few:

- `.bio`: search "bio" in body — "Biome" appears but not class="bio". Correct, unused.
- `.cc`: no.
- `.badge`: no.
- `.mw`: no.
- `.bq`: no.
- `del`: no.
- `span`: no `<span>` tags. Correct.
- `.k`: no.
- `.disabled`: no.
- `.dot`: no.
- `.fl`: no.
- `.tbl`: no.
- `.pg`: no.
- `.r`: no.
- `.pu`: no.
- `.ab`: no.
- `.scx`, `.scy`, `.sms`, `.scr`, `.scg`, `.scb`, `.sct`: no.
- `.bdr`: no.
- `.tgb`: no.
- `.tcb`: no.
- `.tcc`: no.
- `.tr`: no.
- `.bh`: no.
- `.tgy`: no.
- `.br`: no.
- `.on`: no.
- `.bca`: no.
- `#option1`, `#option2`: no.
- `h3`: no.
- `button`: only in an HTML comment.

Also `.tc div, .content div` — both used.

Also note `.tr` conflicts? Not needed.

Also `.at` and `.ac` used only in JS.

Also `.modal img` used.

Also `#al tr:nth-child(1) td` used dynamically.

Now, the user asked to "list the css styles that are not in the body". I'll present the list, grouped, and note the ones used only by JS and the undefined classes used in the body. No file changes needed.

I should be careful about the "MUST return file listing" instruction — that applies only if suggesting changes. Here no changes needed, so no file listing.

Let me also double check `.dox` usage: `<div class="dox yl">` yes.

Check `.poi` usage: yes.

Check `.sca`: `<div class=sca>+17.01, -84.43</div>` yes.

Check `.ic`: `<div class="ic" id="_s848">Dirt</div>` yes.

Check `.tr1`: yes. `.trx`: yes. `.trr`: yes. `.trn`: yes. `.trt`: yes. `.tre`: yes. `.trk`: yes. `.not`: yes. `.now`: yes.

Check `.trc`: yes.

Check `.content`: `<div id="id02" class="content"></div>` yes.

Check `.c`: yes. `.s`: yes. `.p`: yes.

Check `.tc`: yes. `.ib`: yes. `.scp`: yes. `.bc`: yes.

Check `.px`: yes. `.bl`: yes. `.tgg`: yes. `.gr`: yes. `.tgr`: yes. `.tcs`: yes. `.rd`: yes. `.yl`: yes. `.co`: yes. `.tca`: yes. `.tcx`: yes.

Check `.gl`: yes.

Check `#sum`: yes. `#container`: yes. `#id01`, `#id02`: yes.

Good. Now write the answer.

I'll also mention the count. Let me count unused selectors:

Element selectors unused: `del`, `span`, `h3`, `button` (commented out only).
Class selectors unused: .bio, .cc, .badge, .mw, .bq, .k, .disabled, .dot, .fl (with td::first-letter), .tbl, .pg, .r, .pu, .ab, .scx, .scy, .sms, .scr, .scg, .scb, .sct, .bdr, .tgb, .tcb, .tcc, .tr, .bh, .tgy, .br, .on, .bca.
ID selectors unused: #option1, #option2.

That's 4 element + 31 class + 2 id = 37.

Let me count classes: bio(1), cc(2), badge(3), mw(4), bq(5), k(6), disabled(7), dot(8), fl(9), tbl(10), pg(11), r(12), pu(13), ab(14), scx(15), scy(16), sms(17), scr(18), scg(19), scb(20), sct(21), bdr(22), tgb(23), tcb(24), tcc(25), tr(26), bh(27), tgy(28), br(29), on(30), bca(31). Yes 31.

Also note `.tcs,.tca,.tcb,.tcc,.tcx {margin-right:2px}` — tcb and tcc are in that group and unused.

Also mention classes used in body with no CSS rule: `try`, `trb`, `trp`.

Also `.ac` and `.at` used only in JS-generated content.

I'll present this clearly.

</thinking-content-7bbeb8e1441453ad999a0bbba8a46d4b>

I reviewed the `<style>` block in `Journey.html` against the markup in the `<body>` (including the JS that builds markup at runtime). **No code changes are needed** — this is just an audit.

## CSS rules with no matching element in the body

**Element selectors (4)**
| Selector | Note |
|---|---|
| `del` | no `<del>` anywhere |
| `span` | no `<span>` anywhere |
| `h3` | no `<h3>` anywhere |
| `button` | the only `<button>` is inside an HTML comment (`<!--button>Collapse All</button-->`), so it never renders |

**Class selectors (31)**
| Selector | Selector | Selector |
|---|---|---|
| `.bio` | `.cc` | `.badge` |
| `.mw` | `.bq` | `.k` |
| `.disabled` | `.dot` | `.fl` (`.fl td::first-letter`) |
| `.tbl` | `.pg` (`.pg img`) | `.r` |
| `.pu` | `.ab` | `.scx` |
| `.scy` | `.sms` | `.scr` |
| `.scg` | `.scb` | `.sct` |
| `.bdr` (`.bdr img`) | `.tgb` | `.tcb` |
| `.tcc` | `.tr` | `.bh` |
| `.tgy` | `.br` | `.on` |
| `.bca` | | |

Note: `.tcb` and `.tcc` also appear in the grouped rule `.tcs,.tca,.tcb,.tcc,.tcx {margin-right:2px;}` — that part of the group is dead too.

**ID selectors (2)**
| Selector |
|---|
| `#option1` |
| `#option2` |

## Two caveats worth knowing

1. **Used only by generated markup, not the static body:** `.ac` and `.at` (in `#al tr:nth-child(1) td`, `#al`) are applied by `handleLinks()` when it builds the popup table. They *are* live, just not present in the authored HTML.

2. **Classes used in the body that have no CSS rule at all** (the reverse problem): `try`, `trb`, and `trp` — e.g. `<div class="trn try">1</div>`, `<div class="trn trb">['3','1','2']</div>`, `<a class="tre trp">Paroi Major</a>`. These currently inherit only from `.trn` / `.tre`.

If you'd like, I can strip the dead rules out of the `<style>` block, or add definitions for `try` / `trb` / `trp` — just say which.

> Tokens: 49k sent, 3.3k received.  
