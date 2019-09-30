html

```html
<section class="section1"><section class="section2"><section class="section3"><img src="https://mpt.135editor.com/mmbiz/ziadDDQxbCJFSPoWgiaMsOhkic6tTj0utgQqmKKP2N7QdcJ5zj2IWiaibatgkMe9yZ43SQ5jAREEvUiawoAYAvZMqtRg/0?wx_fmt=jpeg"></section><section class="section3"><img src="https://mpt.135editor.com/mmbiz/ziadDDQxbCJFSPoWgiaMsOhkic6tTj0utgQ14rx6ibhpgRQhRa7ic0cykjJlhAAWfS8iadbLxh9g1ZsPpVYGVOEwATqQ/0?wx_fmt=jpeg"></section><section class="section3"><img class="" src="https://mpt.135editor.com/mmbiz/ziadDDQxbCJFSPoWgiaMsOhkic6tTj0utgQBqp8frhdibly6KYYFxAXNPNfjJdnNbCPwgjA64iazTQZuc1z95rtDpqw/0?wx_fmt=jpeg"></section></section></section>
```

css

```css
.section1 {
  margin: 1em auto; 
  white-space: normal; 
  border: 0px none; 
  text-align: center; 
  padding: 0px;
  overflow: hidden;
}

.section2 {
  white-space: nowrap;
  width:100%; 
  overflow-x: scroll;
}

.section3 {
  display: inline-block;
  word-wrap: break-word;
  white-space: normal;
  vertical-align: top;
}

img {
  display: inline-block;width:100%;
}
```