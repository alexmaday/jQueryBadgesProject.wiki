# Welcome to the jQueryBadgesProject wiki!

This is my first wiki ever! For anything! So here goes starting with this first page.

## I want to talk about element creation in jQuery vs. the native, DOM way. 

### The DOM way:

    var el = document.createElement('tag');
    el.innerHTML = 'Blah blah and <em>more</em> blah blah';
    el.classList.add('someclass');    // etc.
    document.getElementBy*something*[index].appendChild(el);   

### In jQuery:

    var el = $('<tag>', {"options": true, "class": "aClass", src: "#", href: "#"}).text('The text of the element and <em>, even</em> more html!');
    $('someElementInPage').append(el);  // DONE

Easy.
    