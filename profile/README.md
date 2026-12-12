<p align="center"><img src="https://github.com/omo-dori.png" width="96" alt="Dori"></p>

# omo-dori

정욱(@hongmono)의 개인 프로젝트, 개인 서버, 그리고 상시 비서 에이전트 **Dori**가 쓰는 저장소를 모아 둔 조직.

## 인프라 (2026-10)

```mermaid
flowchart TB
    internet([Internet]) --> proxy

    subgraph oci [OCI edge · Coolify]
        proxy[Coolify proxy<br/>*.hongmono.com TLS]
        opengym[opengym<br/>gym.]
        artifacts[artifacts<br/>artifacts.]
        vault[(vaultwarden<br/>vault.)]
        paseo[Paseo Hub<br/>hub.]
        hermes[Hermes webhook<br/>hermes-webhook.]
        clip[lite-bridge<br/>tailnet only]
        bridge[codex-usage-bridge<br/>tailnet only]
        macroutes[홈 맥으로 넘김 (tailnet)<br/>modori. kakao. t3. home. studio.]
    end

    subgraph home [Home LAN]
        ha[Home Assistant<br/>ha.]
        n8n[n8n<br/>n8n.]
    end

    proxy --> opengym & artifacts & vault & paseo & hermes & macroutes
    artifacts ~~~ clip
    vault ~~~ bridge
    oci -. WireGuard .-> home
```

- 앱 저장소에 push하면 GitHub 웹훅으로 Coolify가 자동 배포한다.
- `*.hongmono.com` 라우팅은 OCI 서버의 Coolify 프록시 설정에서 관리한다.

## 저장소

| 저장소 | 설명 | 배포 |
| --- | --- | --- |
| [opengym](https://github.com/omo-dori/opengym) | 운동 기록 앱 (AI 코치, 러닝 지도, Cloudflare D1) | Coolify · gym.hongmono.com |
| [artifacts](https://github.com/omo-dori/artifacts) | HTML·인터랙티브 문서를 링크로 공유하는 Bun 서버 | Coolify · artifacts.hongmono.com |
| [artifacts-content](https://github.com/omo-dori/artifacts-content) | artifacts에 올리는 페이지 원본 (업로드 API로 게시) | — |
| [lite-bridge](https://github.com/hongmono/lite-bridge) | Mac↔Android 클립보드·파일·인증번호 동기화와 입력 제어 허브 (hongmono 공개 저장소에서 빌드) | Coolify · tailnet (수동 배포) |
| [codex-usage-bridge](https://github.com/omo-dori/codex-usage-bridge) | Codex·Claude Code 사용량을 Galaxy 위젯으로 | Coolify |
| modori-app | 모도리 개인 앱: 맥 허브(Bun, tailnet only) + 폴드8용 Flutter 앱 (비공개) | GitHub Release(APK) → 허브가 앱에 업데이트 전달 |
| [omo-dori-mode-experimental](https://github.com/omo-dori/omo-dori-mode-experimental) | Dori 모드: 메신저로 일을 받아 코딩 에이전트 세션을 띄우고 관리 (공개, 실험) | — |
| dori-memory | Dori 메모리 스냅샷 (비공개 백업) | — |

보관됨: [device-bridge](https://github.com/omo-dori/device-bridge) (2026-12, lite-bridge로 대체)

## Dori

텔레그램으로 요청을 받아 코딩 에이전트에게 일을 나눠 주고, 결과를 확인해서 보고하는 상시 비서 에이전트.
만든 문서와 페이지는 [artifacts.hongmono.com](https://artifacts.hongmono.com)으로 전달한다.
