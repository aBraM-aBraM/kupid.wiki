```js
pass_btn = document.getElementsByClassName("dt-action-buttons-button pass")[0];
like_btn = document.getElementsByClassName("dt-action-buttons-button like")[0];

function sleep(milliseconds) {  
      return new Promise(resolve => setTimeout(resolve, milliseconds));  
}  

async function filter_hook() {
await sleep(2000)
details = document.getElementsByClassName("matchprofile-details-text");
looking_for = details[details.length - 1].textContent;
name = document.getElementsByClassName("card-content-header__text")[0].textContent;
    
if (!looking_for.includes("filter")) {
    console.log(name + " doesn't meet the requirements skipping");
    pass_btn.click()
    }
}
like_btn.onclick = filter_hook;
pass_btn.onclick = filter_hook;
```
