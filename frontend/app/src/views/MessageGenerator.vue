<template>
  <div class="page-container">
    <main class="content-wrapper">
      <div class="card">
        <h2 class="title">✨ Message Generator</h2>

        <!-- Prompt input -->
        <form @submit.prevent="generateMessage" class="form">
          <input
            v-model="prompt"
            type="text"
            placeholder="Enter your prompt (e.g. Diwali wish)"
            class="input"
          />
          <button type="submit" class="btn">Generate</button>
        </form>

        <!-- Generated message -->
        <div v-if="message" class="message-box">
          <h3>Generated Message:</h3>
          <textarea v-model="message" rows="4"></textarea>
        </div>
      </div>
    </main>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "MessageGenerator",
  data() {
    return {
      prompt: "",
      message: "",
      userName: ""
    };
  },
  mounted() {
    // fetch username from backend when component loads
    axios.get("http://localhost:5000/api/user") // adjust your backend URL
      .then(res => {
        this.userName = res.data.name; // e.g. {"name": "Bhagwati"}
      })
      .catch(() => {
        this.userName = "User"; // fallback
      });
  },
  methods: {
    generateMessage() {
      const templates = {
        diwali: "Hello {name}, Diwali greetings! We wish you the best holiday. Namaste!",
        christmas: "Hello {name}, Merry Christmas! Wishing you joy and happiness this festive season.",
        birthday: "Hello {name}, Happy Birthday! 🎉 May your year be filled with success and joy.",
        "new year": "Hello {name}, Happy New Year! ✨ Wishing you prosperity and good health."
      };

      const lowerPrompt = this.prompt.toLowerCase();
      let template = "Hello {name}, Greetings! Hope you’re doing great."; // default

      for (const keyword in templates) {
        if (lowerPrompt.includes(keyword)) {
          template = templates[keyword];
          break;
        }
      }

      // Replace {name} with actual username
      this.message = template.replace("{name}", this.userName || "Friend");
    }
  }
};
</script>

<style scoped>
.page-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 90vh;
  background: #f4f6f9;
}
.card {
  background: #fff;
  padding: 24px;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  width: 450px;
  text-align: center;
}
.title {
  margin-bottom: 20px;
  font-size: 22px;
  font-weight: bold;
  color: #333;
}
.form {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}
.input {
  flex: 1;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 8px;
}
.btn {
  padding: 10px 16px;
  background: #4caf50;
  color: #fff;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: 0.2s;
}
.btn:hover {
  background: #45a049;
}
.message-box {
  margin-top: 15px;
  text-align: left;
}
textarea {
  width: 100%;
  border-radius: 8px;
  padding: 10px;
  border: 1px solid #ccc;
}
</style>
