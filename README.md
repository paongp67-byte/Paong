async function validateToken() {
  console.log(chalk.blue("Please Wait... Checking Tokens 😁"));

  const validTokens = await fetchValidTokens();
  if (!validTokens.includes(BOT_TOKEN)) {
    console.log(chalk.red("🚫 𝚃𝙾𝙺𝙴𝙽 𝙱𝙴𝙻𝚄𝙼 𝚃𝙴𝚁𝙳𝙰𝙵𝚃𝙰𝚁...."));
    process.exit(1);
  }

  console.log(chalk.green(` 𝚃𝙾𝙺𝙴𝙽 𝚃𝙴𝚁𝙳𝙰𝙵𝚃𝙰𝚁...⠀⠀`));
  startBot();
  initializeWhatsAppConnections();
}

const bot = new TelegramBot(BOT_TOKEN, { polling: true });

function startBot() {
  console.log(
    chalk.red(`
█ 15%
██ 30%
█████ 75%
██████ 100%
⋘ 𝑃𝑙𝑒𝑎𝑠𝑒 𝑤𝑎𝑖𝑡 – 𝑙𝑜𝑎𝑑𝑖𝑛𝑔 𝑑𝑎𝑡𝑎… ⋙ 
`)
  );

  console.log(
    chalk.red(`
[ 𝐓𝐎𝐊𝐄𝐍 𝐓𝐄𝐑𝐃𝐀𝐅𝐓𝐀𝐑 ® ]
`)
  );

  console.log(
    chalk.blue(`
>> [ BOT IS RUNNING ] <<
`)
  );
}

validateToken();

let sock;

function saveActiveSessions(botNumber) {
  try {
    const sessions = [];
    if (fs.existsSync(SESSIONS_FILE)) {
      const existing = JSON.parse(fs.readFileSync(SESSIONS_FILE));
      if (!existing.includes(botNumber)) {
        sessions.push(...existing, botNumber);
      }
    } else {
      sessions.push(botNumber);
    }
    fs.writeFileSync(SESSIONS_FILE, JSON.stringify(sessions));
  } catch (error) {
    console.error("Error saving session:", error);
  }
}
