# Introduction to Typetura

[Typetura](https://typetura.com/) is an [intrinsic typography](https://css-tricks.com/intrinsic-typography-is-the-future-of-styling-text-on-the-web/) technology that makes breakpoints obsolete. It enables you to design with more flexibility, while dramatically reducing code.

Typetura is different from other typesetting methods. Instead of creating a ruleset for every new space where type exists in your layout, Typetura measures and understands those different spaces, and ensures your type adapts perfectly every time. This reduces your code by up to 90%, saving you time designing and developing. For example, if your website is using Typetura, your hero, article links, and trending articles, will use a single headline style that adapts to each of these areas in your layout.

<table>
<tr>
  <th>Feature</th>
  <th><a href="https://typetura.com/" target="_blank">Typetura</a></th>
  <th><a href="https://textblock.io/" target="_blank">Textblock</a>/<a href="https://simplefocus.com/flowtype/" target="_blank">FlowType</a></th>
  <th><a href="https://blog.typekit.com/2016/08/17/flexible-typography-with-css-locks/" target="_blank">Locks</a>/<a href="https://developer.mozilla.org/en-US/docs/Web/CSS/clamp" target="_blank">Clamp</a></th>
  <th><a href="https://developer.mozilla.org/en-US/docs/Web/CSS/@media" target="_blank">Media Queries</a></th>
</tr>
<tr>
  <td>Responsive to viewport</td>
  <td>✅</td>
  <td>✅</td>
  <td>✅</td>
  <td>✅</td>
</tr>
<tr>
  <td>Fluidly responsive</td>
  <td>✅</td>
  <td>✅</td>
  <td>✅</td>
  <td>🚫</td>
</tr>
<tr>
  <td>Responsive to elements</td>
  <td>✅</td>
  <td>✅</td>
  <td>🚫 ¹</td>
  <td>🚫 ¹</td>
</tr>
<tr>
  <td>Authoring in CSS</td>
  <td>✅</td>
  <td>🚫</td>
  <td>✅</td>
  <td>✅</td>
</tr>
<tr>
  <td>Interpolation easing</td>
  <td>✅</td>
  <td>🚫</td>
  <td>🚫</td>
  <td>🚫</td>
</tr>
<tr>
  <td>Adjust variable fonts</td>
  <td>✅</td>
  <td>*️⃣ ²</td>
  <td>🚫</td>
  <td>✅</td>
</tr>
<tr>
  <td>Works with any unit</td>
  <td>✅</td>
  <td>🚫</td>
  <td>🚫</td>
  <td>✅</td>
</tr>
<tr>
  <td>Respects browser font size adjustment (for accessibility)</td>
  <td>✅</td>
  <td>*️⃣ ³</td>
  <td>⚠️ ⁴</td>
  <td>✅</td>
</tr>
<tr>
  <td>Requires JS</td>
  <td>Yes ⁵</td>
  <td>Yes</td>
  <td>No</td>
  <td>No</td>
</tr>
</table>

¹ _This will be supported with the introduction of element queries and corresponding units._

² _Textblock supports weight variations._

³ _Textblock supports this, FlowType does not._

⁴ _Shifts can occur that misalign the interpolation with breakpoints._

⁵ _This JS here is similar to a CSS feature polyfill. Progressively enhanced and 1.47 KB gzipped._