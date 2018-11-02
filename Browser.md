=== Bookmarklet ===
*Execute arbitaray Javascript with Bookmarklet, example:

<code>
javascript:(function(){document.querySelector("#body > div.modal.macro-editor-modal.in > div").style.width = "auto"; document.querySelector("#body > div.modal.macro-editor-modal.in > div > div > div.modal-body > div > ul > li.macro-parameter.mandatory > textarea").style.height = (window.innerHeight - 500) + "px";}())
</code>