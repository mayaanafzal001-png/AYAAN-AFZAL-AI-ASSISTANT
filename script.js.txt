const chatBox = document.getElementById("chat-box");
const userInput = document.getElementById("user-input");
const sendBtn = document.getElementById("send-btn");

// Add your OpenAI API key here
const OPENAI_API_KEY = "YOUR_OPENAI_API_KEY_HERE";

sendBtn.addEventListener("click", sendMessage);
userInput.addEventListener("keypress", function(e){
    if(e.key === "Enter" && !e.shiftKey){
        e.preventDefault();
        sendMessage();
    }
});

function addMessage(content, className){
    const msg = document.createElement("div");
    msg.classList.add("message", className);
    msg.textContent = content;
    chatBox.appendChild(msg);
    chatBox.scrollTop = chatBox.scrollHeight;
}

async function sendMessage(){
    const message = userInput.value.trim();
    if(message === "") return;

    addMessage(message, "user-message");
    userInput.value = "";

    addMessage("Typing...", "ai-message"); // placeholder

    try {
        const response = await fetch("https://api.openai.com/v1/chat/completions", {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
                "Authorization": `Bearer ${OPENAI_API_KEY}`
            },
            body: JSON.stringify({
                model: "gpt-3.5-turbo",
                messages: [{role: "user", content: message}],
                max_tokens: 200
            })
        });

        const data = await response.json();
        const aiText = data.choices[0].message.content;

        // Replace "Typing..." with AI response
        chatBox.lastChild.textContent = aiText;

    } catch (err) {
        chatBox.lastChild.textContent = "Error: Could not get a response.";
        console.error(err);
    }
}
