<script setup>
import SocialIcone from "@/components/socialIcone.vue";
</script>

<template>


  <div id="top-line">
    <img src="../assets/yannPhoto.jpg" alt="me" id="profile-img" width="250px" height="300px">
    <div id="line">
      <p>
        Je suis <span class="text-highlight-1">Ketchouang Ngasseu Yann</span>, <br>
        Ingenieur en Informatique
      </p>
      <div id ="social">
        <SocialIcone img="logoFacebook" alt="FaceBook" link="https://web.facebook.com/watch?v=580059614960516&_rdc=1&_rdr#"/>
        <SocialIcone img="logoYoutube" alt="Youtube" link="https://web.facebook.com/watch?v=580059614960516&_rdc=1&_rdr#"/>

      </div>
    </div>
  </div>
</template>

<style scoped>
#top-line {
  margin-top: 50px;
  width: 100%;
  height: 300px;
}

#top-line #profile-img {
  float: left;
  margin-right: 50px;
}

#top-line #line {
  float: left;
  transform: translateY(40%);
  text-align: center;
}

#top-line p {
  font-size: 42px;
  line-height: 60px;
}

#top-line p span {
  font-weight: bold;
}

#social {
  margin-top: 15px;
}

@media screen and (max-width: 905px) {
  #top-line #profile-img {
    display: none;
  }

  #top-line #line {
    float: none;
    transform: translateY(0%);
  }

  #top-line p {
    font-size: 36px;
  }
}
</style>