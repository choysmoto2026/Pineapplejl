<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Overview</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }
    body { background: #f3f5f8; color: #222; }
    .app { max-width: 480px; margin: 0 auto; min-height: 100vh; background: #f7f8fa; }

    /* Top bar */
    .topbar {
      display: flex; align-items: center; justify-content: space-between;
      padding: 14px 16px; background: #f4f6f9; position: relative;
    }
    .topbar-left { display: flex; align-items: center; gap: 12px; font-weight: 500; font-size: 16px; color: #2d5be3; }
    .topbar-left a { text-decoration: none; color: #2d5be3; font-size: 18px; }
    .help-icon {
      display: inline-flex; align-items: center; justify-content: center;
      width: 16px; height: 16px; border-radius: 50%; border: 1px solid #6b7280;
      color: #6b7280; font-size: 11px; margin-left: 4px;
    }

    /* Filter dropdown */
    .filter-wrap { position: relative; }
    .filter-btn {
      background: none; border: none; color: #2d5be3; font-weight: 500;
      font-size: 14px; cursor: pointer; display: inline-flex; align-items: center; gap: 4px;
    }
    .filter-menu {
      display: none; position: absolute; right: 0; top: 120%;
      background: #fff; border: 1px solid #e5e7eb; border-radius: 8px;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.1); min-width: 135px; z-index: 20; overflow: hidden;
    }
    .filter-menu.open { display: block; }
    .filter-option {
      width: 100%; background: none; border: none; text-align: left;
      padding: 10px 14px; font-size: 13px; color: #222; cursor: pointer;
    }
    .filter-option:hover { background: #f3f6fc; color: #2d5be3; }
    .filter-option.active { font-weight: 600; color: #2d5be3; background: #eef3fe; }

    /* Upper blank chart area */
    .upper-area { background: #fff; padding: 12px 14px 20px; min-height: 230px; }
    .tabs { display: inline-flex; background: #f0f2f5; border-radius: 20px; padding: 3px; }
    .tab { border: none; background: transparent; padding: 6px 18px; border-radius: 16px; font-size: 13px; cursor: pointer; color: #777; }
    .tab.active { background: #fff; color: #222; font-weight: 500; box-shadow: 0 1px 2px rgba(0,0,0,0.06); }

    /* Team header & stat grid */
    .section-header { display: flex; align-items: center; justify-content: space-between; padding: 12px 14px 4px; font-weight: 600; font-size: 15px; color: #222; }
    .stats-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; padding: 8px 12px; }
    .stat-box {
      position: relative; border-radius: 8px; padding: 12px 8px; text-align: left;
      border: 1px solid transparent; cursor: pointer;
    }
    .bg-peach { background: #fdf5f3; }
    .bg-lavender { background: #f5f4fc; }
    .bg-pink { background: #fbf3fa; }
    .bg-mint { background: #f2fbf4; }
    .bg-cyan { background: #f1f9fc; }

    .stat-box.selected { border-color: #d97777; background: #fdf5f3; }
    .stat-box.selected::before {
      content: ""; position: absolute; top: -6px; left: 50%; transform: translateX(-50%) rotate(45deg);
      width: 10px; height: 10px; background: #fdf5f3; border-left: 1px solid #d97777; border-top: 1px solid #d97777;
    }

    .stat-top { display: flex; align-items: center; gap: 5px; margin-bottom: 6px; }
    .dot { width: 4px; height: 10px; border-radius: 2px; flex-shrink: 0; }
    .dot-orange { background: #f97316; }
    .dot-purple { background: #7c3aed; }
    .dot-pink { background: #d946ef; }
    .dot-green { background: #22c55e; }
    .dot-blue { background: #0ea5e9; }
    .dot-red { background: #ef4444; }
    .stat-value { font-weight: 600; font-size: 16px; color: #222; }
    .stat-label { font-size: 11px; color: #6b7280; line-height: 1.25; }

    /* Summary rows */
    .summary-list { background: #fff; margin: 8px 12px 24px; border-radius: 10px; overflow: hidden; }
    .summary-row {
      display: flex; justify-content: space-between; align-items: center;
      padding: 13px 14px; border-bottom: 1px solid #f2f3f5; font-size: 14px;
    }
    .summary-row:last-child { border-bottom: none; }
    .summary-label { color: #555; }
    .summary-val { font-weight: 500; color: #222; }
    .text-blue { color: #3b82f6; }
    .text-green { color: #22c55e; }
  </style>
</head>
<body>
  <div class="app">
    <header class="topbar">
      <div class="topbar-left">
        <a href="#" aria-label="Back">&lt;</a>
        <span>Overview <span class="help-icon">?</span></span>
      </div>

      <div class="filter-wrap">
        <button class="filter-btn" id="filterBtn" type="button">
          <span id="filterLabel">7-days</span> <span>∨</span>
        </button>
        <div class="filter-menu" id="filterMenu" role="menu">
          <button class="filter-option" data-range="today" type="button">Today</button>
          <button class="filter-option" data-range="yesterday" type="button">Yesterday</button>
          <button class="filter-option active" data-range="7-days" type="button">7-days</button>
          <button class="filter-option" data-range="this-month" type="button">This month</button>
        </div>
      </div>
    </header>

    <section class="upper-area">
      <div class="tabs" role="tablist">
        <button class="tab active" role="tab" aria-selected="true">Logins</button>
        <button class="tab" role="tab" aria-selected="false">Team P&amp;L</button>
      </div>
    </section>

    <div class="section-header">
      <span id="teamMemberText">Team member 8,940</span>
    </div>

    <section class="stats-grid" aria-label="Team metrics">
      <div class="stat-box selected bg-peach">
        <div class="stat-top"><span class="dot dot-orange"></span><span class="stat-value" id="valLogins">2,845</span></div>
        <div class="stat-label">Logins</div>
      </div>
      <div class="stat-box bg-lavender">
        <div class="stat-top"><span class="dot dot-purple"></span><span class="stat-value" id="valRegisters">642</span></div>
        <div class="stat-label">Registers</div>
      </div>
      <div class="stat-box bg-pink">
        <div class="stat-top"><span class="dot dot-pink"></span><span class="stat-value" id="valBetCount">16,890</span></div>
        <div class="stat-label">Bet count</div>
      </div>
      <div class="stat-box bg-mint">
        <div class="stat-top"><span class="dot dot-green"></span><span class="stat-value" id="valPromotions">615</span></div>
        <div class="stat-label">Promotions</div>
      </div>
      <div class="stat-box bg-peach">
        <div class="stat-top"><span class="dot dot-orange"></span><span class="stat-value" id="valRegFirstDep">512</span></div>
        <div class="stat-label">Register first deposits</div>
      </div>
      <div class="stat-box bg-cyan">
        <div class="stat-top"><span class="dot dot-blue"></span><span class="stat-value" id="valFirstDep">538</span></div>
        <div class="stat-label">First deposits</div>
      </div>
      <div class="stat-box bg-peach">
        <div class="stat-top"><span class="dot dot-red"></span><span class="stat-value" id="valDeposits">3,720</span></div>
        <div class="stat-label">Deposits</div>
      </div>
      <div class="stat-box bg-lavender">
        <div class="stat-top"><span class="dot dot-purple"></span><span class="stat-value" id="valWithdrawals">1,290</span></div>
        <div class="stat-label">Withdrawals</div>
      </div>
    </section>

    <section class="summary-list" aria-label="Financial summary">
      <div class="summary-row">
        <span class="summary-label">Deposit</span>
        <span class="summary-val" id="sumDeposit">964,850.00</span>
      </div>
      <div class="summary-row">
        <span class="summary-label">Withdrawal Amount</span>
        <span class="summary-val" id="sumWithdrawal">412,300.00</span>
      </div>
      <div class="summary-row">
        <span class="summary-label">Bonus</span>
        <span class="summary-val text-blue" id="sumBonus">86,420.50</span>
      </div>
      <div class="summary-row">
        <span class="summary-label">Valid bet</span>
        <span class="summary-val text-blue" id="sumValidBet1">6,845,910.40</span>
      </div>
      <div class="summary-row">
        <span class="summary-label">Win/Loss</span>
        <span class="summary-val text-green" id="sumWinLoss1">552,550.00</span>
      </div>
      <div class="summary-row">
        <span class="summary-label">Valid bet</span>
        <span class="summary-val text-blue" id="sumValidBet2">6,845,910.40</span>
      </div>
      <div class="summary-row">
        <span class="summary-label">Win/Loss</span>
        <span class="summary-val text-green" id="sumWinLoss2">552,550.00</span>
      </div>
      <div class="summary-row">
        <span class="summary-label">Team P&amp;L</span>
        <span class="summary-val text-green" id="sumTeamPnl">466,129.50</span>
      </div>
      <div class="summary-row">
        <span class="summary-label">Team Rebate</span>
        <span class="summary-val text-green" id="sumTeamRebate">34,229.55</span>
      </div>
      <div class="summary-row">
        <span class="summary-label">First Deposit Amount</span>
        <span class="summary-val" id="sumFirstDepAmt">269,000.00</span>
      </div>
    </section>
  </div>

  <script>
    const datasets = {
      "today": {
        label: "Today",
        teamMember: "Team member 8,940",
        logins: "390",
        registers: "88",
        betCount: "2,340",
        promotions: "82",
        regFirstDep: "70",
        firstDep: "74",
        deposits: "515",
        withdrawals: "178",
        depositAmt: "134,200.00",
        withdrawalAmt: "57,400.00",
        bonusAmt: "12,050.00",
        validBet: "952,400.50",
        winLoss: "76,800.00",
        teamPnl: "64,750.00",
        teamRebate: "4,762.00",
        firstDepAmt: "37,000.00"
      },
      "yesterday": {
        label: "Yesterday",
        teamMember: "Team member 8,940",
        logins: "425",
        registers: "96",
        betCount: "2,510",
        promotions: "90",
        regFirstDep: "78",
        firstDep: "82",
        deposits: "560",
        withdrawals: "194",
        depositAmt: "146,850.00",
        withdrawalAmt: "62,900.00",
        bonusAmt: "13,120.00",
        validBet: "1,042,180.25",
        winLoss: "83,950.00",
        teamPnl: "70,830.00",
        teamRebate: "5,210.90",
        firstDepAmt: "41,000.00"
      },
      "7-days": {
        label: "7-days",
        teamMember: "Team member 8,940",
        logins: "2,845",
        registers: "642",
        betCount: "16,890",
        promotions: "615",
        regFirstDep: "512",
        firstDep: "538",
        deposits: "3,720",
        withdrawals: "1,290",
        depositAmt: "964,850.00",
        withdrawalAmt: "412,300.00",
        bonusAmt: "86,420.50",
        validBet: "6,845,910.40",
        winLoss: "552,550.00",
        teamPnl: "466,129.50",
        teamRebate: "34,229.55",
        firstDepAmt: "269,000.00"
      },
      "this-month": {
        label: "This month",
        teamMember: "Team member 14,620",
        logins: "9,840",
        registers: "2,480",
        betCount: "64,350",
        promotions: "2,190",
        regFirstDep: "2,045",
        firstDep: "2,145",
        deposits: "14,280",
        withdrawals: "4,920",
        depositAmt: "3,890,500.00",
        withdrawalAmt: "1,645,200.00",
        bonusAmt: "342,890.00",
        validBet: "27,450,820.75",
        winLoss: "2,245,300.00",
        teamPnl: "1,902,410.00",
        teamRebate: "137,254.10",
        firstDepAmt: "1,072,500.00"
      }
    };

    const filterBtn = document.getElementById("filterBtn");
    const filterMenu = document.getElementById("filterMenu");
    const filterLabel = document.getElementById("filterLabel");
    const options = document.querySelectorAll(".filter-option");

    filterBtn.addEventListener("click", (e) => {
      e.stopPropagation();
      filterMenu.classList.toggle("open");
    });

    document.addEventListener("click", () => {
      filterMenu.classList.remove("open");
    });

    options.forEach((opt) => {
      opt.addEventListener("click", () => {
        const key = opt.dataset.range;
        const d = datasets[key];

        options.forEach((o) => o.classList.remove("active"));
        opt.classList.add("active");
        filterLabel.textContent = d.label;

        document.getElementById("teamMemberText").textContent = d.teamMember;
        document.getElementById("valLogins").textContent = d.logins;
        document.getElementById("valRegisters").textContent = d.registers;
        document.getElementById("valBetCount").textContent = d.betCount;
        document.getElementById("valPromotions").textContent = d.promotions;
        document.getElementById("valRegFirstDep").textContent = d.regFirstDep;
        document.getElementById("valFirstDep").textContent = d.firstDep;
        document.getElementById("valDeposits").textContent = d.deposits;
        document.getElementById("valWithdrawals").textContent = d.withdrawals;

        document.getElementById("sumDeposit").textContent = d.depositAmt;
        document.getElementById("sumWithdrawal").textContent = d.withdrawalAmt;
        document.getElementById("sumBonus").textContent = d.bonusAmt;
        document.getElementById("sumValidBet1").textContent = d.validBet;
        document.getElementById("sumWinLoss1").textContent = d.winLoss;
        document.getElementById("sumValidBet2").textContent = d.validBet;
        document.getElementById("sumWinLoss2").textContent = d.winLoss;
        document.getElementById("sumTeamPnl").textContent = d.teamPnl;
        document.getElementById("sumTeamRebate").textContent = d.teamRebate;
        document.getElementById("sumFirstDepAmt").textContent = d.firstDepAmt;

        filterMenu.classList.remove("open");
      });
    });

    document.querySelectorAll(".stat-box").forEach((box) => {
      box.addEventListener("click", () => {
        document.querySelectorAll(".stat-box").forEach((b) => b.classList.remove("selected"));
        box.classList.add("selected");
      });
    });

    document.querySelectorAll(".tab").forEach((tab) => {
      tab.addEventListener("click", () => {
        document.querySelectorAll(".tab").forEach((t) => {
          t.classList.remove("active");
          t.setAttribute("aria-selected", "false");
        });
        tab.classList.add("active");
        tab.setAttribute("aria-selected", "true");
      });
    });
  </script>
</body>
</html>
