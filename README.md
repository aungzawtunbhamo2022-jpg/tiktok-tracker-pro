# tiktok-tracker-pro
function updateStats(index){
 let a = accounts[index];

 let followers = prompt("Followers အရေအတွက်", a.followers);
 if(followers === null) return;

 let likes = prompt("Likes အရေအတွက်", a.likes);
 if(likes === null) return;

 let views = prompt("Views အရေအတွက်", a.views);
 if(views === null) return;

 a.followers = Math.max(0, Number(followers) || 0);
 a.likes = Math.max(0, Number(likes) || 0);
 a.views = Math.max(0, Number(views) || 0);

 saveData();

 alert("Statistics သိမ်းဆည်းပြီးပါပြီ!");
}
