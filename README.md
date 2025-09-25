Using the div Tag for Grouping HTML Elements
Description

The <div> tag is used to group multiple HTML elements together so that you can apply styles or other actions to them as a single block.

Unlike <span>, which targets small pieces of text, <div> is used for grouping larger blocks of content.

You can assign a class to a <div> and then use CSS to style all its contents at once.

Example:
<div class="block1">
    <p>Text</p>
    <p>Text</p>
</div>
<div class="block2">
    <p>Text</p>
    <p>Text</p>
</div>

.block1 {
    color: red;
}
.block2 {
    color: green;
}

Tasks

Given three <div> blocks containing headings and paragraphs:

Make the content of the first <div> red, the second green, and the third blue.

Assign a separate class to each <div> for styling.

Given four <div> blocks containing headings and paragraphs:

Make the content of the first and third <div> red, and the second and fourth green.

Assign one class to the first and third <div>, and another class to the second and fourth <div>.
