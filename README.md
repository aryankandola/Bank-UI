# Bank-UI
Exp 2 full stack -1 code:
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Responsive Banking UI</title>

<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        background: #f2f2f2;
    }

    .card {
        max-width: 520px;
        margin: 60px auto;
        background: #fff;
        padding: 40px;
        border-radius: 12px;
        box-shadow: 0 10px 25px rgba(0,0,0,0.15);
        text-align: center;
    }

    .balance {
        font-size: 42px;
        font-weight: bold;
        margin-bottom: 35px;
    }

    label {
        display: block;
        font-size: 22px;
        text-align: left;
        margin-bottom: 8px;
    }

    input {
        width: 100%;
        padding: 14px;
        font-size: 18px;
        border-radius: 8px;
        border: 2px solid #cfd8dc;
        outline: none;
    }

    .btn-group {
        display: flex;
        justify-content: space-between;
        gap: 20px;
        margin-top: 30px;
    }

    button {
        flex: 1;
        padding: 16px;
        font-size: 22px;
        font-weight: bold;
        border: none;
        border-radius: 10px;
        color: white;
        cursor: pointer;
    }

    .deposit {
        background: linear-gradient(to right, #0d47ff, #2979ff);
    }

    .withdraw {
        background: linear-gradient(to right, #ff1a1a, #ff3d3d);
    }

    .message {
        margin-top: 30px;
        font-size: 26px;
        font-weight: bold;
        color: red;
    }

    /* Responsive */
    @media (max-width: 600px) {
        .card {
            margin: 20px;
            padding: 25px;
        }

        .balance {
            font-size: 34px;
        }

        button {
            font-size: 18px;
        }
    }
</style>
</head>

<body>

<div class="card">
    <div class="balance">
        Balance: $<span id="balance">1000</span>
    </div>

    <label>Amount</label>
    <input type="number" id="amount" placeholder="">

    <div class="btn-group">
        <button class="deposit" onclick="deposit()">Deposit</button>
        <button class="withdraw" onclick="withdraw()">Withdraw</button>
    </div>

    <div class="message" id="message"></div>
</div>

<script>
    let balance = 1000;

    function deposit() {
        let amt = Number(document.getElementById("amount").value);
        let msg = document.getElementById("message");

        if (amt <= 0 || isNaN(amt)) {
            msg.textContent = "Invalid amount!";
            return;
        }

        balance += amt;
        document.getElementById("balance").textContent = balance;
        msg.textContent = "";
        document.getElementById("amount").value = "";
    }

    function withdraw() {
        let amt = Number(document.getElementById("amount").value);
        let msg = document.getElementById("message");

        if (amt <= 0 || isNaN(amt) || amt > balance) {
            msg.textContent = "Invalid amount!";
            return;
        }

        balance -= amt;
        document.getElementById("balance").textContent = balance;
        msg.textContent = "";
        document.getElementById("amount").value = "";
    }
</script>

</body>
</html>

