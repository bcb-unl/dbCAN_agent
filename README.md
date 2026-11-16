# dbCAN Agent — User Guide

> Annotate your protein sequences for carbohydrate-active enzymes by simply chatting with Claude.

---

## What is the dbCAN Agent?

The dbCAN Agent lets you run professional CAZyme annotation analyses by describing what you want in plain English — no command-line tools, no scripts, no technical setup beyond a one-time configuration of Claude Desktop.

You upload your file through a private link Claude gives you, tell Claude what to do, and it handles everything else: submitting the job, waiting for it to finish, and presenting your results in a readable summary.

Your files, jobs, and results are private to you. Nobody else using the agent can see them.

---

## One-Time Setup

You only need to do this once.

### 1. Install Node.js

**Mac:**
```bash
brew install node
```

**Windows:**

1. Go to [nodejs.org](https://nodejs.org) and download the **LTS** installer (the left-hand button — recommended for most users)
2. Run the `.msi` installer and follow the prompts, keeping all default options
3. When asked about "Tools for Native Modules", you can leave that unchecked
4. Once installed, open **Command Prompt** or **PowerShell** and verify:
```
node --version
npm --version
```
Both should print a version number. If they don't, restart your terminal and try again.

**Linux (Ubuntu / Debian):**
```bash
# Install Node.js via NodeSource (recommended — gets a current version)
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verify
node --version
npm --version
```

**Linux (Fedora / RHEL / CentOS):**
```bash
curl -fsSL https://rpm.nodesource.com/setup_lts.x | sudo bash -
sudo dnf install -y nodejs

# Verify
node --version
npm --version
```

**Linux (Arch):**
```bash
sudo pacman -S nodejs npm
```

> **Note:** Avoid installing Node.js through `apt` or `yum` directly without the NodeSource script — the default repositories often ship an outdated version that may not work with mcp-remote.

### 2. Install mcp-remote

Open a terminal and run:
```bash
npm install -g mcp-remote
```

### 3. Connect Claude Desktop to the dbCAN Agent

Open the Claude Desktop configuration file:

| System | Location |
|---|---|
| **Mac** | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| **Windows** | `%APPDATA%\Claude\claude_desktop_config.json` |

Add the following (if the file already has other entries, add just the `"dbcan"` block inside `"mcpServers"`):

```json
{
  "mcpServers": {
    "dbcan": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://pro.unl.edu/dbcan-agent/sse",
        "--transport",
        "sse-only"
      ]
    }
  }
}
```

### 4. Restart Claude Desktop

Fully quit and relaunch Claude Desktop.

The first time Claude connects, a browser tab may open and close on its own — that's the agent registering your computer. No account, password, or API key is needed. You're ready.

---

## Step 1 — Ask Claude for an Upload Link

Files are uploaded through a **private link that Claude generates for you**. Start a conversation and say:

```
Give me an upload link
```
```
I want to upload a file
```

Claude replies with a URL. Open it in your browser, choose your FASTA or GFF3 file, and click **Upload**. The confirmation page shows the exact filename stored on the server — use that name when you talk to Claude.

- The link is valid for **30 minutes** and works for multiple uploads (e.g. a FASTA and its GFF3). If it expires, just ask Claude for a new one.
- Files uploaded through your link are visible only to you.
- Opening `https://pro.unl.edu/dbcan-agent/upload-form` directly, without a link from Claude, will not work.

**Accepted formats:** `.faa` `.fasta` `.fa` `.fna` `.gff` `.gff3` — up to **20 MB**

---

## Step 2 — Tell Claude What to Do

Describe your goal in plain language. Two workflows are available.

---

### Workflow A — CAZyme Annotation

**What you need:** a protein FASTA file (`.faa`, `.fasta`, or `.fa`)

**What you get:**
- Total proteins analyzed
- Number and % annotated as CAZymes
- Top CAZyme families identified
- Breakdown by CAZy class (GH, GT, PL, CE, AA, CBM)

**Example prompts:**

```
Annotate myproteome.faa
```
```
Run CAZyme annotation on ecoli_proteins.fasta
```
```
What CAZymes are in aspergillus.faa?
```
```
Analyze bacteroides.faa for carbohydrate-active enzymes and give me a breakdown by CAZy class
```

Claude will submit the job and check back automatically every 30 seconds. Jobs typically take **5–30 minutes** depending on proteome size. Just leave the conversation open.

---

### Workflow B — CAZyme Gene Clusters & Substrate Prediction

**What you need:** a protein FASTA file **and** a GFF3 annotation file (upload both through the same link)

**What you get:** everything in Workflow A, plus:
- CAZyme Gene Clusters (CGCs) identified in the genome
- Composition of each cluster
- Predicted substrates the organism can degrade (e.g., starch, cellulose, pectin, xylan), ranked by evidence

**Example prompts:**

```
Annotate myfile.faa with GFF myfile.gff3 and predict substrates
```
```
Run the full pipeline on bacteroides.faa and bacteroides.gff3
```
```
Identify CAZyme clusters in myorganism.faa using annotation file myorganism.gff3
```
```
What polysaccharides can this organism degrade? Files are myfile.faa and myfile.gff3
```
```
Full substrate prediction for bacteroides_uniformis.faa using bacteroides_uniformis.gff3
```

---

## Example Prompts — Quick Reference

| What you want | Say this to Claude |
|---|---|
| Upload a file | `"Give me an upload link"` |
| See your uploaded files | `"List my uploaded files"` |
| Annotate a protein file | `"Annotate myfile.faa"` |
| See CAZy class breakdown | `"Annotate myfile.faa and show a breakdown by CAZy class"` |
| Full substrate prediction | `"Annotate myfile.faa with GFF myfile.gff3 and predict substrates"` |
| Find pectin-degrading clusters | `"Which gene clusters in myfile are predicted to degrade pectin?"` |
| Annotate a genome DNA file | `"Annotate genome.fna, mode is prok"` |
| See your jobs | `"List my jobs"` |
| Check a job in progress | `"What's the status of my annotation job?"` |
| Get results after a job finishes | `"What were the results of the myfile.faa annotation?"` |
| Count a specific enzyme class | `"How many GH enzymes were found in myfile.faa?"` |
| Check for a specific family | `"Are there any PL enzymes in myproteome.faa?"` |

---

## Tips

**Large proteomes** — For files with more than 10,000 proteins, jobs can take up to 30 minutes. Claude will keep polling and report back automatically. You don't need to do anything.

**Genomic DNA instead of proteins** — If your file is a nucleotide FASTA (`.fna`) rather than a protein FASTA, tell Claude `mode is prok` and it will handle gene prediction automatically. No separate GFF file needed.

```
Annotate genome.fna, mode is prok
```

**CAZyme annotation only** — If you don't need gene cluster analysis, just provide the FASTA file. Claude will run annotation only and won't ask for a GFF.

**Check what's already uploaded** — You can ask Claude at any time:
```
List my uploaded files
```

**Use the exact filename** — When the upload confirmation page shows `bacteroides_uniformis_proteins.faa`, use that full name when talking to Claude, not a shortened version.

**Expired upload link** — If the upload page says the link has expired, ask Claude for a new one. Files you already uploaded are not affected.

**Rate limit** — Each user can submit 10 jobs per hour. If you hit the limit, Claude tells you when the quota resets and resubmits automatically.

---

## Privacy

- Your uploaded files and jobs are tied to your Claude Desktop installation and are not visible to other users.
- Results are summarized in the chat; raw output files stay on the compute server and are not exposed.
- Uploaded files and results may be cleaned up periodically. Keep your own copies.

---

*Questions or issues? Contact the dbCAN team at the University of Nebraska–Lincoln.*
