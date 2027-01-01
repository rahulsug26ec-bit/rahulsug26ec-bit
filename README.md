<div align="center">

<img src="assets/header.svg" width="100%" alt="Rahul Jayanth Kumar S — Embedded Systems · IoT · Edge AI" />

<a href="https://github.com/rahulsug26ec-bit"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2800&pause=900&color=00D9FF&center=true&vCenter=true&multiline=false&repeat=true&width=720&height=45&lines=%3E+ECE+%40+Francis+Xavier+Engineering+College;%3E+Embedded+Systems+%C2%B7+IoT+%C2%B7+Edge+AI;%3E+Writing+C+for+microcontrollers;%3E+Building+NEXVISION+on+ESP32-S3;%3E+Build+%3E+Sign+up" alt="Typing SVG" /></a>

<a href="https://www.linkedin.com/in/rahuljayanthkumar/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://github.com/rahulsug26ec-bit/visai-2027-edge-ai-vision"><img src="https://img.shields.io/badge/Featured-NEXVISION-7C3AED?style=for-the-badge&logo=espressif&logoColor=white" /></a>
<a href="https://github.com/rahulsug26ec-bit?tab=repositories"><img src="https://img.shields.io/badge/All-Projects-00D9FF?style=for-the-badge&logo=github&logoColor=black" /></a>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C3AED,100:00D9FF&height=3" width="100%" />

## `01` — SYSTEM PROFILE

<img src="assets/terminal.svg" width="100%" alt="Terminal: whoami, stack by status, NEXVISION status" />

```yaml
name        : Rahul Jayanth Kumar S  (aka Rocky)
degree      : B.E. Electronics & Communication Engineering  · 2026 – 2030
college     : Francis Xavier Engineering College, Tirunelveli
domain      : Embedded Systems | IoT | Edge AI
now_building: NEXVISION – on-chip vision inspection on ESP32-S3 (design stage)
philosophy  : Build > Sign up   ·   Learn > Build > Test > Improve
status      : Year 1 · constantly learning
```

> I'm a first-year ECE student who likes taking hardware apart in my head: how a sensor talks to a chip, how a tiny board can run AI, and how to turn that into something useful on a real production line.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C3AED,100:00D9FF&height=3" width="100%" />

## `02` — PROFILE.FIRMWARE

<sub>My profile written the way I write embedded C. Verified: compiles with zero warnings using <code>clang 22 -std=c11 -Wall -Wextra -pedantic -Werror</code>.</sub>

```c
/* rocky.h — engineer descriptor, packed for a 32-bit MCU */
#include <stdint.h>
#include <stdbool.h>
#include <assert.h>

typedef enum { USING = 0u, LEARNING = 1u, NEXT = 2u } skill_state_t;

typedef struct __attribute__((packed)) {
    const char   *name;
    skill_state_t state : 2;   /* moves USING only after a real project proves it */
} skill_t;

typedef enum {
    ST_LEARN, ST_DESIGN, ST_BUILD, ST_TEST, ST_IMPROVE, ST_COUNT
} loop_state_t;

typedef struct {
    const char    *id;
    uint16_t       year_start, year_end;
    uint8_t        semester;
    volatile bool  hw_started;        /* true only when real hardware work begins */
    const skill_t *stack;
    uint8_t        stack_len;
} engineer_t;

static const skill_t STACK[] = {
    {"C", USING}, {"Git", USING}, {"Tinkercad", USING},
    {"Arduino", LEARNING}, {"ESP32-S3", LEARNING}, {"MATLAB", LEARNING}, {"KiCad", LEARNING},
    {"TinyML", NEXT}, {"MQTT", NEXT}, {"Linux", NEXT},
};
static_assert(sizeof STACK / sizeof STACK[0] <= UINT8_MAX, "stack overflow (the fun kind)");

static engineer_t rocky = {
    .id = "Rahul Jayanth Kumar S", .year_start = 2026, .year_end = 2030,
    .semester = 1, .hw_started = false,   /* design stage: parts not ordered yet */
    .stack = STACK, .stack_len = sizeof STACK / sizeof STACK[0],
};

/* the only state machine that never halts */
static inline loop_state_t next(loop_state_t s) { return (loop_state_t)((s + 1u) % ST_COUNT); }

int main(void) {
    for (loop_state_t s = ST_LEARN;; s = next(s)) {
        if (s == ST_TEST && !rocky.hw_started) continue;   /* no test, no claim */
    }
}
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C3AED,100:00D9FF&height=3" width="100%" />

## `03` — TECHNOLOGY STACK

<table>
<tr>
<td width="33%" valign="top">

**🟢 Currently using**<br/><sub>what I work with now</sub>

<img src="https://skillicons.dev/icons?i=c,git,github&theme=dark" /><br/>
<img src="https://img.shields.io/badge/Tinkercad-1477D1?style=flat-square&logo=autodesk&logoColor=white" />
<img src="https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white" />

</td>
<td width="33%" valign="top">

**🟡 Currently learning**<br/><sub>actively studying</sub>

<img src="https://skillicons.dev/icons?i=arduino,python,matlab&theme=dark" /><br/>
<img src="https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white" />
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white" />

</td>
<td width="33%" valign="top">

**🔵 Exploring next**<br/><sub>on the roadmap</sub>

<img src="https://skillicons.dev/icons?i=cpp,linux,vscode&theme=dark" /><br/>
<img src="https://img.shields.io/badge/TinyML-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" />
<img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" />
<img src="https://img.shields.io/badge/LTspice-0B3D91?style=flat-square" />

</td>
</tr>
</table>

<sub>No expertise claimed without evidence. Items move left as projects prove them.</sub>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C3AED,100:00D9FF&height=3" width="100%" />

## `04` — FEATURED PROJECT

<table>
<tr>
<td>

### 👁️ NEXVISION — Ultra-Low-Cost Edge AI Vision Inspection System
<sub>Ultra-Low-Cost Edge AI-Based Vision System for Real-Time Quality Inspection in Automobile Manufacturing Using ESP32-S3</sub>
**VISAI 2027 · Ashok Leyland PS 01 · Team Lead**

**Status: Design Stage.** A proposed ESP32-S3-based first-line visual screening system for automotive manufacturing checkpoints, giving a **PASS / ALERT** indication for component presence, incorrect orientation and defined visible defects. AI inference is proposed to run locally on the ESP32-S3, without requiring a PC, GPU or cloud-based inference. An optional Raspberry Pi handles central monitoring, logging and defect-trend analysis; it is not required for inference. Intended to supplement existing inspection, not replace certified inspectors.

- 📷 OV2640 camera → lightweight quantised CNN (proposed; TFLite Micro / ESP-DL)
- 🔁 CAPTURE → PROCESS → INFER → DECIDE → INDICATE
- 🟢 Green LED = PASS · 🔴 red LED + buzzer = ALERT · 🟡 low confidence = manual verification
- 📡 Result over Wi-Fi (MQTT) to an optional Raspberry Pi monitoring dashboard
- 🎯 Targets, not measured: >95% accuracy, sub-second response · indicative cost ≈ ₹1,815 – ₹3,020 per unit

| Stage | Status |
|:--|:--|
| Problem study | ✅ Done |
| Project proposal (VISAI 2027 abstract) | ✅ Done |
| System architecture | 📄 Documented (proposed) |
| Hardware selection | 🔵 In progress: shortlist prepared; final selection and purchasing pending |
| Firmware | ⏳ Planned |
| Dataset | ⏳ Planned |
| AI model | ⏳ Planned |
| Physical prototype | ⏳ Not completed |
| Measured performance | ⏳ Pending (published only after real tests) |

<a href="https://github.com/rahulsug26ec-bit/visai-2027-edge-ai-vision"><img src="https://img.shields.io/badge/EXPLORE_PROJECT-00D9FF?style=for-the-badge&logo=github&logoColor=black" /></a>

</td>
</tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C3AED,100:00D9FF&height=3" width="100%" />

## `05` — NEXVISION PIPELINE

> ⚠️ **Proposed firmware design — not implemented.** This is the planned structure for NEXVISION. No firmware has been written or run on hardware yet; results will be added only after real tests.

```c
/* nexvision_task.c — PROPOSED design, not implemented (ESP32-S3, dual-core LX7) */
#define FRAME_W 96
#define FRAME_H 96
#define THRESH  0.80f                     /* tuned later on real data */

static QueueHandle_t q_frames;            /* core 0: capture  ->  core 1: infer */

void cam_task(void *arg) {                /* pinned to core 0 */
    for (;;) {
        camera_fb_t *fb = esp_camera_fb_get();           /* OV2640, grayscale */
        if (!fb) continue;
        if (xQueueSend(q_frames, &fb, 0) != pdTRUE) esp_camera_fb_return(fb);
    }
}

void infer_task(void *arg) {              /* pinned to core 1 */
    camera_fb_t *fb;
    int8_t in[FRAME_W * FRAME_H];
    for (;;) {
        xQueueReceive(q_frames, &fb, portMAX_DELAY);
        quantize_u8_to_s8(fb->buf, in, sizeof in);        /* int8 input tensor */
        esp_camera_fb_return(fb);
        float p_defect = model_run(in);                   /* TFLite Micro / ESP-DL */
        verdict_t v = (p_defect > THRESH) ? ALERT
                    : (p_defect > 1.0f - THRESH) ? MANUAL_CHECK   /* unsure: ask a person */
                    : PASS;
        gpio_set_level(LED_RED, v == ALERT);
        gpio_set_level(LED_GRN, v == PASS);
        mqtt_publish("line1/verdict", v);                 /* dashboard */
    }
}
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C3AED,100:00D9FF&height=3" width="100%" />

## `06` — 2027 ROADMAP

- [ ] Ship the NEXVISION prototype with real test results (24 Feb 2027)
- [ ] Finish NPTEL *Problem Solving through Programming in C*
- [ ] Build and document 3 embedded / IoT projects here

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C3AED,100:00D9FF&height=3" width="100%" />

## `07` — ENGINEERING PRINCIPLES

| Principle | Approach |
|:--|:--|
| 🧠 **Learn** | Understand the fundamentals first |
| 📐 **Design** | Plan before implementation |
| 🔧 **Build** | Turn concepts into working systems |
| 🧪 **Test** | Verify with real evidence, not claims |
| 🔁 **Improve** | Learn from every iteration |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C3AED,100:00D9FF&height=3" width="100%" />

## `08` — TELEMETRY

<sub>Live data from GitHub, rebuilt automatically. Numbers are small because I started in Dec 2026; they grow with real work.</sub>

<div align="center">

<a href="https://gitshine.com/stats/rahulsug26ec-bit"><img src="https://gitshine.com/card/rahulsug26ec-bit?theme=night" width="100%" alt="GitHub stats card" /></a>

<img height="165" src="https://streak-stats.demolab.com?user=rahulsug26ec-bit&theme=radical&hide_border=true&background=080B20&ring=00D9FF&fire=7C3AED&currStreakLabel=00D9FF" />

<img src="https://gitshine.com/trophy?username=rahulsug26ec-bit&theme=radical&no-frame=true&no-bg=true&column=-1&margin-w=10" width="100%" alt="Trophies" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=rahulsug26ec-bit&bg_color=080B20&color=00D9FF&line=7C3AED&point=FFFFFF&area=true&area_color=00D9FF&hide_border=true&radius=10" width="100%" alt="Activity graph" />

</div>

<table>
<tr>
<td width="50%" valign="top"><img src="metrics/overview.svg" width="100%" alt="Overview" /></td>
<td width="50%" valign="top"><img src="metrics/isocalendar.svg" width="100%" alt="Isometric calendar" /></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="metrics/repositories.svg" width="100%" alt="Featured repository" /></td>
<td width="50%" valign="top"><img src="metrics/languages.svg" width="100%" alt="Languages" /><br/><img src="metrics/followup.svg" width="100%" alt="Issues and pull requests" /></td>
</tr>
</table>

<img src="profile-3d-contrib/profile-night-rainbow.svg" width="100%" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rahulsug26ec-bit/rahulsug26ec-bit/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/rahulsug26ec-bit/rahulsug26ec-bit/output/github-snake.svg" width="100%" />
</picture>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C3AED,100:00D9FF&height=3" width="100%" />

## `09` — CONNECT

<div align="center">

<a href="https://www.linkedin.com/in/rahuljayanthkumar/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://github.com/rahulsug26ec-bit"><img src="https://img.shields.io/badge/GitHub-111827?style=for-the-badge&logo=github&logoColor=white" /></a>

*Open to learning, collaboration and embedded / IoT opportunities.*

<sub><code>Build &gt; Sign up</code></sub>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00D9FF,50:302b63,100:080B20&height=130&section=footer" width="100%" />
