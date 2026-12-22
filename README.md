

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Metropolitan Police | MDT</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #edf1f5;
    color: #172638;
}

header {
    background: #071b33;
    color: white;
    padding: 24px;
    border-bottom: 4px solid #d7b34a;
}

.header {
    max-width: 1000px;
    margin: auto;
}

header h1 {
    margin: 0;
    font-size: 22px;
}

header p {
    color: #b9c8d8;
    font-size: 12px;
    letter-spacing: 1px;
}

main {
    max-width: 850px;
    margin: 40px auto;
    padding: 20px;
}

.panel {
    background: white;
    border-radius: 10px;
    border: 1px solid #d9e1ea;
    overflow: hidden;
}

.panel-header {
    padding: 22px;
    border-bottom: 1px solid #ddd;
}

.panel-header h2 {
    margin: 0;
    color: #071b33;
}

.panel-body {
    padding: 25px;
}

.field {
    margin-bottom: 20px;
}

label {
    display: block;
    font-weight: bold;
    margin-bottom: 8px;
    font-size: 14px;
}

input, select {
    width: 100%;
    padding: 13px;
    border: 1px solid #cbd5e1;
    border-radius: 6px;
    font-size: 14px;
}

button {
    padding: 13px 22px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-weight: bold;
    font-size: 14px;
}

button:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}

.primary {
    background: #1768a8;
    color: white;
}

.bookon {
    background: #16845b;
    color: white;
}

.bookoff {
    background: #b83b43;
    color: white;
}

.status {
    margin-top: 20px;
    padding: 12px;
    border-radius: 6px;
    display: none;
    font-size: 13px;
}

.success {
    display: block;
    background: #e6f5eb;
    color: #176343;
}

.error {
    display: block;
    background: #fff0f0;
    color: #a52b32;
}

#mdt {
    display: none;
}

.session {
    padding: 15px;
    background: #f1f5f9;
    border-radius: 6px;
    margin-bottom: 25px;
}

footer {
    text-align: center;
    color: #718096;
    font-size: 11px;
    padding: 20px;
}
</style>
</head>

<body>

<header>
    <div class="header">
        <h1></h1>
        <p></p>
    </div>
</header>

<main>

<!-- LOGIN PAGE -->

<section class="panel" id="login">

    <div class="panel-header">
        <h2>MDT Personnel Login</h2>
    </div>

    <div class="panel-body">

        <div class="field">
            <label>Police Staff Name</label>
            <input type="text" id="name"
            placeholder="Enter your roleplay name">
        </div>

        <div class="field">
            <label>Warrant Number</label>
            <input type="text" id="warrant"
            maxlength="6" inputmode="numeric"
            placeholder="Enter your six-digit warrant number">
        </div>

        <button class="primary" onclick="login()">
            Continue to MDT
        </button>

        <div class="status" id="loginStatus"></div>

    </div>
</section>


<!-- MAIN MDT -->

<section class="panel" id="mdt">

    <div class="panel-header">
        <h2>Duty Management</h2>
    </div>

    <div class="panel-body">

        <div class="session">
            <strong id="officerName"></strong>
            <p id="officerWarrant"></p>
            <strong id="dutyStatus">NOT BOOKED ON</strong>
        </div>

        <div class="field">
            <label>Select Division</label>

            <select id="division" onchange="updateCallsigns()">
                <option value="">Select a division</option>
                <option value="Emergency Response Policing Team (IRV)">
                    Emergency Response Policing Team IRV
                </option>
                <option value="Emergency Response Policing Team (PTV)">
                    Emergency Response Policing Team PTV
                </option>
            </select>
        </div>

        <div class="field">
            <label>Select Callsign</label>

            <select id="callsign" onchange="checkSelection()" disabled>
                <option value="">Select a division first</option>
            </select>
        </div>

        <button class="bookon" id="bookOn"
        onclick="bookOn()" disabled>
            Book On
        </button>

        <button class="bookoff" id="bookOff"
        onclick="bookOff()" disabled>
            Book Off
        </button>

        <div class="status" id="dutyMessage"></div>

    </div>
</section>

</main>

<footer>
   UKWR
</footer>


<script>

// ====================================
// DISCORD WEBHOOK CONFIGURATION
// ====================================

const Online_webhook = "https://discord.com/api/webhooks/1584209808263749782/_Y4VPws_6Wc9N0qC1RePQbtG_Wr7LRSnmBVNgWnOpzZIlB03jhJ3AVW3HACitO033I-T";
const Offline_webhook = "https://discord.com/api/webhooks/1584742014497329294/EK-RwrVwJKm3_uIAkNJJV8c3f2U9s3VYSR2S-vdcKgNrP2tCS5-SrQMIV1SWrJrv5tSm";


// ====================================
// OFFICER INFORMATION
// ====================================

let officer = "";
let warrantNumber = "";
let isBookedOn = false;
let shiftStartTime = null;


// ====================================
// LOGIN
// ====================================

function login() {

    const name = document.getElementById("name").value.trim();
    const warrant = document.getElementById("warrant").value.trim();

    if (!name) {
        return loginError("Please enter your roleplay name.");
    }

    if (!/^\d{6}$/.test(warrant)) {
        return loginError("Your warrant number must contain exactly six digits.");
    }

    officer = name;
    warrantNumber = warrant;

    document.getElementById("login").style.display = "none";
    document.getElementById("mdt").style.display = "block";

    document.getElementById("officerName").textContent = officer;
    document.getElementById("officerWarrant").textContent =
        "Warrant Number: " + warrantNumber;
}

function loginError(message) {

    const status = document.getElementById("loginStatus");

    status.textContent = message;
    status.className = "status error";
}


// ====================================
// CALLSIGN SELECTION
// ====================================

function updateCallsigns() {

    const division = document.getElementById("division").value;
    const callsign = document.getElementById("callsign");

    callsign.innerHTML = '<option value="">Select a callsign</option>';

    let start = 0;
    let end = 0;

    if (division.includes("(IRV)")) {
        start = 114;
        end = 128;
    }

    if (division.includes("(PTV)")) {
        start = 140;
        end = 148;
    }

    for (let i = start; i <= end; i++) {

        const option = document.createElement("option");

        option.value = "AW-" + i;
        option.textContent = "AW-" + i;

        callsign.appendChild(option);
    }

    callsign.disabled = !division;

    checkSelection();
}

function checkSelection() {

    const division = document.getElementById("division").value;
    const callsign = document.getElementById("callsign").value;

    document.getElementById("bookOn").disabled =
        !division || !callsign || isBookedOn;
}


// ====================================
// WEBHOOK SENDER
// ====================================

async function sendWebhook(url, title, colour, duration = null) {

    if (!url) {
        throw new Error("Webhook URL has not been configured.");
    }

    const division = document.getElementById("division").value;
    const callsign = document.getElementById("callsign").value;

    const fields = [
        {
            name: "Police Staff Name",
            value: officer,
            inline: true
        },
        {
            name: "Police Callsign",
            value: callsign,
            inline: true
        },
        {
            name: "Division",
            value: division,
            inline: false
        }
    ];

    if (duration !== null) {
        fields.push({
            name: "Total Shift Duration",
            value: duration,
            inline: false
        });
    }

    const payload = {

        username: "Metropolitan Police MDT",

        embeds: [{
            title: title,
            color: colour,

            fields: fields,

            footer: {
                text: "Metropolitan Police Service | MDT Duty Log"
            },

            timestamp: new Date().toISOString()
        }]
    };

    const response = await fetch(url, {
        method: "POST",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify(payload)
    });

    if (!response.ok) {
        throw new Error("Webhook failed. Check your webhook URL.");
    }
}


// ====================================
// BOOK ON
// ====================================

async function bookOn() {

    if (isBookedOn) return;

    const button = document.getElementById("bookOn");
    const message = document.getElementById("dutyMessage");

    button.disabled = true;

    try {

        await sendWebhook(
            Online_webhook,
            "Officer Booked On",
            0x16845b
        );

        // Record shift start after successful webhook
        shiftStartTime = Date.now();

        isBookedOn = true;

        document.getElementById("dutyStatus").textContent = "BOOKED ON";

        document.getElementById("division").disabled = true;
        document.getElementById("callsign").disabled = true;

        document.getElementById("bookOff").disabled = false;

        message.textContent = "You have successfully booked on.";
        message.className = "status success";

    } catch (error) {

        button.disabled = false;

        message.textContent = error.message;
        message.className = "status error";
    }
}


// ====================================
// BOOK OFF
// ====================================

async function bookOff() {

    if (!isBookedOn || !shiftStartTime) return;

    const button = document.getElementById("bookOff");
    const message = document.getElementById("dutyMessage");

    button.disabled = true;

    try {

        // Calculate shift duration
        const shiftEndTime = Date.now();

        const totalMilliseconds = shiftEndTime - shiftStartTime;

        const totalSeconds = Math.floor(totalMilliseconds / 1000);

        const hours = Math.floor(totalSeconds / 3600);

        const minutes = Math.floor((totalSeconds % 3600) / 60);

        const seconds = totalSeconds % 60;

        const duration =
            `${hours} hours, ${minutes} minutes, ${seconds} seconds`;

        // Send book-off webhook including duration
        await sendWebhook(
            Offline_webhook,
            "Officer Booked Off",
            0xb83b43,
            duration
        );

        isBookedOn = false;
        shiftStartTime = null;

        document.getElementById("dutyStatus").textContent = "BOOKED OFF";

        document.getElementById("division").disabled = false;
        document.getElementById("callsign").disabled = false;

        document.getElementById("bookOn").disabled = false;

        message.textContent =
            "You have successfully booked off. Total shift: " + duration;

        message.className = "status success";

    } catch (error) {

        button.disabled = false;

        message.textContent = error.message;
        message.className = "status error";
    }
}


// ====================================
// WARRANT NUMBER VALIDATION
// ====================================

document.getElementById("warrant").addEventListener("input", function() {

    this.value = this.value.replace(/\D/g, "").slice(0, 6);

});

</script>

</body>
</html>
