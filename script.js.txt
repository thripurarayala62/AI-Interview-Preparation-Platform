
const questions = {
    Java: [
        {
            q: "What is OOP in Java?",
            keywords: ["object", "class", "encapsulation", "inheritance"]
        },
        {
            q: "What is the difference between JDK and JRE?",
            keywords: ["development", "runtime", "compiler"]
        },
        {
            q: "What is inheritance in Java?",
            keywords: ["class", "parent", "child", "extends"]
        }
    ],

    Python: [
        {
            q: "What are Python lists?",
            keywords: ["ordered", "mutable", "elements"]
        },
        {
            q: "What is a function in Python?",
            keywords: ["def", "reusable", "code"]
        }
    ],

    HTML: [
        {
            q: "What is the purpose of HTML?",
            keywords: ["structure", "webpage", "elements"]
        },
        {
            q: "What are HTML semantic tags?",
            keywords: ["header", "footer", "article", "section"]
        }
    ],

    JavaScript: [
        {
            q: "What is JavaScript?",
            keywords: ["programming", "interactive", "web"]
        },
        {
            q: "What is the difference between let and const?",
            keywords: ["variable", "reassign", "constant"]
        }
    ],

    DBMS: [
        {
            q: "What is a primary key?",
            keywords: ["unique", "identify", "record"]
        },
        {
            q: "What is normalization?",
            keywords: ["database", "redundancy", "tables"]
        }
    ]
};

let currentQuestion = null;
let total = 0;
let completed = 0;

function getQuestion() {
    const subject = document.getElementById("subject").value;
    const list = questions[subject];

    currentQuestion = list[Math.floor(Math.random() * list.length)];

    document.getElementById("questionBox").innerHTML =
        `<h3>${currentQuestion.q}</h3>`;

    document.getElementById("answer").value = "";

    document.getElementById("feedback").style.display = "none";
}

function evaluateAnswer() {
    const answer = document.getElementById("answer").value
        .trim().toLowerCase();

    if (!currentQuestion) {
        alert("Please get a question first!");
        return;
    }

    if (!answer) {
        alert("Please write your answer!");
        return;
    }

    const matched = currentQuestion.keywords.filter(word =>
        answer.includes(word)
    );

    const score = Math.round(
        matched.length / currentQuestion.keywords.length * 100
    );

    total++;

    if (score >= 50) {
        completed++;
    }

    const feedback = document.getElementById("feedback");

    feedback.style.display = "block";

    feedback.innerHTML = `
        <h3>Answer Evaluation</h3>
        <h2>${score}% Keyword Match</h2>
        <p>Matched Keywords: ${matched.join(", ") || "None"}</p>
        <p>${score >= 50 ?
        "Good attempt! Keep improving." :
        "Review the topic and try again."}</p>
        <small>This is a basic keyword-based evaluation, not a full AI assessment.</small>
    `;

    document.getElementById("total").innerText = total;
    document.getElementById("correct").innerText = completed;

    document.getElementById("accuracy").innerText =
        Math.round((completed / total) * 100) + "%";
}
