# CTM — Development Setup

## 1. Prerequisites

| Tool | Version |
|------|---------|
| [JDK 17 (Oracle)](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html) | 17 |
| [Maven](https://maven.apache.org/download.cgi) | 3.8+ |
| [Node.js](https://nodejs.org/) | 22+ |
| [pnpm](https://pnpm.io/installation) | — |
| [Git](https://git-scm.com/downloads) | — |
| [IntelliJ IDEA](https://www.jetbrains.com/idea/download/) | — |

## 2. Clone

```bash
# Backend
git clone http://47.236.135.77:8091/ctm/backend/alpha-java-cloud.git
git clone http://47.236.135.77:8091/ctm/backend/alpha-workflow.git

# Frontend
git clone http://47.236.135.77:8091/ctm/frontend/alpha-web-vue3.git
```

## 3. Maven & IntelliJ

**Layout** — same parent folder:

```text
├── alpha-java-cloud/
├── alpha-workflow/
├── alpha-web-vue3/
└── installation/setting.xml
```

1. Copy [`setting.xml`](./setting.xml) → `installation/`. Set `<localRepository>` to that folder.
2. `git checkout dev` in each repo.
3. Open **alpha-java-cloud** in IntelliJ.
4. **Settings → Maven** — override settings file and local repo to `installation/` → reload Maven.

![Maven](./p2.png)

5. **Project Structure → Project** — SDK **17**.

![Project Structure](./p3.png)

6. Maven **install** on root POM.

## 4. Run config (`alpha-java-cloud`)

**Nacos** — `Ctrl+Shift+R` (In Project):

| Find | Replace |
|------|---------|
| `${NACOS_USER}` | `nacos` |
| `${NACOS_PASSWORD}` | `nacos` |
| `${NACOS_ADDR}` | `http://116.197.154.113:30099` |
| `${NACOS_NAMESPACE_ID}` | `develop` |

![Replace in Files](./p4.png)

**VM options** — **Run → Edit Configurations** → **VM options** (JDK 17):

![VM options](./p5.png)

**Gateway** (`AlphaGatewayApplication`):

```text
-Xms512m -Xmx1024m --add-opens=java.base/java.lang=ALL-UNNAMED
```

**Other services:**

```text
--add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.reflect=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.math=ALL-UNNAMED --add-opens=java.base/sun.net.util=ALL-UNNAMED --add-opens=java.base/java.io=ALL-UNNAMED --add-opens=java.base/java.net=ALL-UNNAMED --add-opens=java.base/java.nio=ALL-UNNAMED --add-opens=java.base/java.security=ALL-UNNAMED --add-opens=java.base/java.text=ALL-UNNAMED --add-opens=java.base/java.time=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.base/jdk.internal.module=ALL-UNNAMED --add-opens=java.base/sun.security.util=ALL-UNNAMED
```

## 5. Frontend (`alpha-web-vue3`)

In the project root:

1. Create **`.env.development.local`** (use your team’s env values).
2. In **`package.json`**, set:

```json
"vue-plugin-hiprint": "^0.0.60",
"vue3-tree-org": "4.1.0-beta.6"
```

3. Install and run:

```bash
pnpm install
pnpm run dev
```