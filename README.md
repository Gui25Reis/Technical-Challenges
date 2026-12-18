# Technical Challenges

Centralized repository for technical challenges from selection processes I have participated in.

> Documentations in this repository was written with AI assistance.

## About

<p align="justify">
    This repository centralizes technical challenges from real selection processes. Each challenge is kept as a standalone project, preserving the original context, company, and problem scope.
</p>

<p align="justify">
    Some challenges live in their own repositories and are referenced here as submodules, keeping their history and context intact. Others are stored directly in this repository.
</p>

## Challenges

> [!NOTE]
> Some selection processes are kept private because they are recent.

<table>
  <tr>
    <th>Company</th>
    <th>Language</th>
    <th>Type</th>
    <th>Description</th>
    <th>Process</th>
  </tr>
  <tr>
    <td><a href="Challenges/Stone/">Stone</a></td>
    <td><img src="https://img.shields.io/badge/Swift-FA7343?style=flat-square&logo=swift&logoColor=white" alt="Swift"/></td>
    <td><img src="https://img.shields.io/badge/Project-2383E2?style=flat-square&logoColor=white" alt="Project"/></td>
    <td>Rick and Morty API consumption with character listing and filtering</td>
    <td><!-- No stage information for this process --></td>
  </tr>
  <tr>
    <td><a href="Challenges/Itau/">Itau</a></td>
    <td><img src="https://img.shields.io/badge/Swift-FA7343?style=flat-square&logo=swift&logoColor=white" alt="Swift"/></td>
    <td><img src="https://img.shields.io/badge/Project-2383E2?style=flat-square&logoColor=white" alt="Project"/></td>
    <td>Marvel API consumption focused on the characters endpoint</td>
    <td>
<details>
<summary>Stages</summary>

```mermaid
flowchart LR
    classDef done fill:#2da44e,stroke:#1a7f37,color:#fff
    classDef passed fill:#8c959f,stroke:#6e7781,color:#fff
    classDef stop fill:#cf222e,stroke:#a40e26,color:#fff
    classDef next fill:#0969da,stroke:#0550ae,color:#fff
    classDef todo fill:#fff,stroke:#8c959f,color:#57606a
    classDef left fill:#e16f24,stroke:#bc4c00,color:#fff
    S0(["Initial chat"]) --> S1(["Technical test"]) --> S2(["HR alignment"])
    class S0 passed
    class S1,S2 left
```

</details>
    </td>
  </tr>
  <tr>
    <td><a href="Challenges/Novibet/">Novibet</a></td>
    <td><img src="https://img.shields.io/badge/Swift-FA7343?style=flat-square&logo=swift&logoColor=white" alt="Swift"/></td>
    <td><img src="https://img.shields.io/badge/Project-2383E2?style=flat-square&logoColor=white" alt="Project"/></td>
    <td>Live games API with real-time match updates and per-game timers</td>
    <td>
<details>
<summary>Stages</summary>

```mermaid
flowchart LR
    classDef done fill:#2da44e,stroke:#1a7f37,color:#fff
    classDef passed fill:#8c959f,stroke:#6e7781,color:#fff
    classDef stop fill:#cf222e,stroke:#a40e26,color:#fff
    classDef next fill:#0969da,stroke:#0550ae,color:#fff
    classDef todo fill:#fff,stroke:#8c959f,color:#57606a
    S0(["Recruiter screening"]) --> S1(["Technical interview"]) --> S2(["Technical challenge"]) --> S3(["Code review interview"]) --> S4(["Offer"])
    class S0 done
    class S1 done
    class S2 done
    class S3 done
    class S4 done
```

</details>
    </td>
  </tr>
  <tr>
    <td><a href="Challenges/Uber/">Uber</a></td>
    <td><img src="https://img.shields.io/badge/Swift-FA7343?style=flat-square&logo=swift&logoColor=white" alt="Swift"/></td>
    <td><img src="https://img.shields.io/badge/Exercise-9065B0?style=flat-square&logoColor=white" alt="Exercise"/></td>
    <td>N-ary tree boundary traversal, plus the <a href="Challenges/Uber/PrepKit.pdf">interview prep kit</a> and the <a href="Challenges/Uber/PrepKit-Coding.pdf">coding interview guide</a> sent by the recruiter</td>
    <td>
<details>
<summary>Stages</summary>

```mermaid
flowchart LR
    classDef done fill:#2da44e,stroke:#1a7f37,color:#fff
    classDef passed fill:#8c959f,stroke:#6e7781,color:#fff
    classDef stop fill:#cf222e,stroke:#a40e26,color:#fff
    classDef next fill:#0969da,stroke:#0550ae,color:#fff
    classDef todo fill:#fff,stroke:#8c959f,color:#57606a
    S0(["Talent team chat"]) --> S1(["HackerRank"]) --> S2(["Hiring manager chat"]) --> S3(["Technical interview"]) --> S4(["Exercise"]) --> S5(["Team interview"]) --> S6(["Decision"])
    class S0 passed
    class S1 stop
    class S2 todo
    class S3 todo
    class S4 todo
    class S5 todo
    class S6 todo
```

</details>
    </td>
  </tr>
  <tr>
    <td><a href="Challenges/Doordash/">DoorDash</a></td>
    <td><img src="https://img.shields.io/badge/Swift-FA7343?style=flat-square&logo=swift&logoColor=white" alt="Swift"/></td>
    <td><img src="https://img.shields.io/badge/Exercise-9065B0?style=flat-square&logoColor=white" alt="Exercise"/></td>
    <td>Contains the coding rounds and the interview prep kits from their selection process. Study material: <a href="https://www.youtube.com/watch?v=Os8sUysCbHU">Pragmatic System Design (DoorDash Brazil)</a></td>
    <td>
<details>
<summary>Stages</summary>

```mermaid
flowchart LR
    classDef done fill:#2da44e,stroke:#1a7f37,color:#fff
    classDef passed fill:#8c959f,stroke:#6e7781,color:#fff
    classDef stop fill:#cf222e,stroke:#a40e26,color:#fff
    classDef next fill:#0969da,stroke:#0550ae,color:#fff
    classDef todo fill:#fff,stroke:#8c959f,color:#57606a
    D1(["Recruiter screening"]) --> D2(["Round 1: iOS Challenge"]) --> R2
    subgraph R2["Round 2 (in parallel)"]
        direction TB
        D3(["AI Code Craft"])
        D4(["Debugging"])
        D5(["System Design"])
        D6(["Hiring manager"])
    end
    class D1,D2 passed
    class D3,D4,D5,D6 stop
```

</details>
    </td>
  </tr>
  <tr>
    <td>Codelitt</td>
    <td><img src="https://img.shields.io/badge/Swift-FA7343?style=flat-square&logo=swift&logoColor=white" alt="Swift"/></td>
    <td><img src="https://img.shields.io/badge/Exercise-9065B0?style=flat-square&logoColor=white" alt="Exercise"/></td>
    <td>Technical interview questions + exercise</td>
    <td>
<details>
<summary>Stages</summary>

```mermaid
flowchart LR
    classDef done fill:#2da44e,stroke:#1a7f37,color:#fff
    classDef passed fill:#8c959f,stroke:#6e7781,color:#fff
    classDef stop fill:#cf222e,stroke:#a40e26,color:#fff
    classDef next fill:#0969da,stroke:#0550ae,color:#fff
    classDef todo fill:#fff,stroke:#8c959f,color:#57606a
    classDef left fill:#e16f24,stroke:#bc4c00,color:#fff
    S0(["Recruiter screening"]) --> S1(["Technical interview"]) --> S2(["Live coding"]) --> S3(["CTO conversation"]) --> S4(["Client conversation"])
    class S0,S1,S2 passed
    class S3 next
    class S4 todo
``` 

</details>
    </td>
  </tr>
  <tr>
    <td>Bradesco</td>
    <td><img src="https://img.shields.io/badge/Swift-FA7343?style=flat-square&logo=swift&logoColor=white" alt="Swift"/></td>
    <td><img src="https://img.shields.io/badge/Exercise-9065B0?style=flat-square&logoColor=white" alt="Exercise"/></td>
    <td>HackerRank: questions + algorithm exercise (Triangle Area)</td>
    <td>
<details>
<summary>Stages</summary>

```mermaid
flowchart LR
    classDef done fill:#2da44e,stroke:#1a7f37,color:#fff
    classDef passed fill:#8c959f,stroke:#6e7781,color:#fff
    classDef stop fill:#cf222e,stroke:#a40e26,color:#fff
    classDef next fill:#0969da,stroke:#0550ae,color:#fff
    classDef todo fill:#fff,stroke:#8c959f,color:#57606a
    S0(["LinkedIn screening"]) --> S1(["LANDtech interview"]) --> S2(["Bradesco registration"]) --> S3(["HackerRank"]) --> S4(["Manager interview"]) --> S5(["Offer accepted"])
    class S0 done
    class S1 done
    class S2 done
    class S3 done
    class S4 done
    class S5 done
```

</details>
    </td>
  </tr>
</table>

<details>
<summary>Process legend</summary>

| Color | Meaning |
|---|---|
| ![Green](https://img.shields.io/badge/-2da44e?style=flat-square) Green | Process completed |
| ![Gray](https://img.shields.io/badge/-8c959f?style=flat-square) Gray | Stage passed |
| ![Red](https://img.shields.io/badge/-cf222e?style=flat-square) Red | Stage where the process ended for me |
| ![Orange](https://img.shields.io/badge/-e16f24?style=flat-square) Orange | Stage passed, but I left the process (declined the offer) |
| ![Blue](https://img.shields.io/badge/-0969da?style=flat-square) Blue | Next step, process in progress |
| ![White](https://img.shields.io/badge/-ffffff?style=flat-square) White | Stage still ahead |

</details>


## Author
<table>
  <tr>
    <td align="center">
      <a href="https://github.com/Gui25Reis">
        <img src="https://avatars1.githubusercontent.com/u/48360732" width="100px;" alt="Gui Reis's profile picture at GitHub"/><br>
        <sub>
          <b>Gui Reis</b>
        </sub>
      </a>
    </td>
</table>
