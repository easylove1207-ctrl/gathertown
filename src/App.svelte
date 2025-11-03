<script>
  import { getDatabase, ref, set, onValue } from "firebase/database";
  import me from './assets/me.png'
  import { onMount } from 'svelte';
  
  let name = '유도은';
  let direction = "down";
  let frame = 0;
  let moving = false;
  let keys = {};
  let frames = {
    down:  [ {x:12, y:11}, {x:57, y:11}, {x:102, y:11} ],
    left:  [ {x:12, y:82}, {x:57, y:82}, {x:102, y:82} ],
    right: [ {x:12, y:153}, {x:57, y:153}, {x:102, y:153} ],
    up:    [ {x:12, y:225}, {x:57, y:225}, {x:102, y:225} ]
  };

  $: position = {x:100, y:100};

  const db = getDatabase();
  const meRef = ref(db, 'position');


  function handleKeydown(e) {
    keys[e.key] = true;
    updatePosition();
  }

  function handleKeyup(e) {
    keys[e.key] = false;
    if (!Object.values(keys).some(v => v)) {
      moving = false;
      frame = 0;
    }
  }

  function updatePosition() {
    moving = false;
    const step = 10;
    if (keys["ArrowUp"]) { position.y -= step; direction = "up"; moving = true; }
    if (keys["ArrowDown"]) { position.y += step; direction = "down"; moving = true; }
    if (keys["ArrowLeft"]) { position.x -= step; direction = "left"; moving = true; }
    if (keys["ArrowRight"]) { position.x += step; direction = "right"; moving = true; }

    set(meRef, position);
  }


  setInterval(() => {
    if (moving) {
      frame = (frame + 1) % 3;
    } else {
      frame = 0;
    }
  }, 200);

  onMount(()=> {
    onValue(meRef, (snapshot) => {
        const data = snapshot.val();
        if (data) position = data;
      });
      window.addEventListener('keydown', handleKeydown);
      window.addEventListener('keyup', handleKeyup);
      return () => {
        window.removeEventListener('keydown', handleKeydown);
        window.removeEventListener('keyup', handleKeyup);
      };
  });
   

</script>

<main>
  <div class="me" style="left:{position.x}px; top:{position.y}px;">
    <div class='me_name'>{name}</div>
    <div class="frame-container">
      <img src={me} alt="" class="sprite" style="left: {-frames[direction][frame].x}px; top: {-frames[direction][frame].y}px;">
    </div>
  </div>
</main>

<style>

  main {
    position: relative;
    overflow: hidden;
    width: 95vw;
    height: 95vh;
    border: 1px solid #ccc;
    overflow: hidden;
    background-image: url('https://i.pinimg.com/736x/ed/09/a5/ed09a5253e58cc4308641a56fe04c239.jpg');
    background-size: cover;
    background-position: center;
  }

  .frame-container{
    position: relative;
    width: 45px;
    height: 70px;
    overflow: hidden;
  }

  .me_name {
    white-space: nowrap;
    font-size: 15px
  }

  .me {
    position: absolute;
    width: 40px;
    height: 40px;
    transition: all 0.1s linear;
  }

  .sprite {
    position: absolute;
  }
</style>

