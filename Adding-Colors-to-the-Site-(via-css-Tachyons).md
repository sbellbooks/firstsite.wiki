This is probably a temporary fix, and this css isn't minified or otherwise properly prepped for use. Nor can it be easily generated on the fly ... 

add a single block of the below code to a file named colors.css in static/css — change the hex name and color name accordingly; copy as many times as you need [from here](https://jameschambers.co/writing/tachyons-custom-colours/)

.off-white {
  color: #F9F9F9;
  &:visited {
    color: #F9F9F9
  }
}
.bg-off-white {
  background-color: #F9F9F9;
}
.b--off-white {
  border-color: #F9F9F9;
}
.hover-bg-off-white {
  &:focus,
  &:active,
  &:hover {
    background-color: #F9F9F9;
  }
}
.hover-bg-off-white:hover,
.hover-bg-off-white:visited:hover {
  color: #F9F9F9;
}
