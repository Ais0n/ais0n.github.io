<script setup>
// import HelloWorld from "./components/HelloWorld.vue";
import "./column.css";
import me from "./assets/atchi.jpg";
import Rigel from "./assets/Rigel.jpg";
import NL2Rigel from "./assets/NL2Rigel.png";
import Havoc from "./assets/havoc.png";
import TI from "./assets/TI.png";
import SV from "./assets/StructVizor.png";
import VP from "./assets/vipera.png";
// import VP2 from "./assets/vipera2.png";
import RB from "./assets/ridgebuilder.png";
import XV from "./assets/xavier.png";
import PC from "./assets/puzzleclone.png";
import KV from "./assets/keditvis.png";
import WS from "./assets/webseek.png";
import CE from "./assets/cerebra.png";
import SPE from "./assets/skillpe.png";
import MASIF from "./assets/masif.png";
import KLING from "./assets/kling-v4.png";
import TTPE from "./assets/ttpe.png";
import FLOWCRED from "./assets/flowcred.png";
import {
  GithubOutlined,
  TwitterOutlined,
  MailOutlined,
  LinkedinOutlined
} from '@ant-design/icons-vue';
import { ref } from 'vue'
const publications = ref({
  // "Under Review / In progress": [{
  //   title: "Vipera: Towards systematic auditing of generative text-to-image models at scale",
  //   links: [],
  //   imgsrc: VP,
  //   authors: ["Yanwei Huang", "Wesley Hanwen Deng", "Sijia Xiao", "Motahhare Eslami", "Ken Holstein", "Jason Hong", "Adam Perer"],
  //   venue: "ACM CHI",
  //   venue_full: "CHI Late-Breaking Work 2025 (Under Review)",
  //   note: "test",
  // }],
  "2027": [
    {
      title: "TTPE: Test-Time Policy Evolution for Agentic Text-to-Video Refinement",
      links: [{
        name: "Paper",
        href: "https://openreview.net/forum?id=R2Mr0dlFxw"
      }],
      imgsrc: TTPE,
      showFullImage: true,
      authors: ["Shujie Li", "Binzong Geng", "Yuanhong Zheng", "Wentao Gu", "Yang Shi", "Jinfeng Xu", "Yanwei Huang", "Minghui Guo", "Mingxuan Zhu", "Guanghu Yuan", "Wenhao Yuan", "Tengfei Liu", "Yifan Dai", "Min Yang", "Yuanxing Zhang", "Edith Cheuk-Han Ngai"],
      venue: "ICLR",
      venue_full: "ICLR 2027",
    },
    {
      title: "FlowCred: Hierarchical Credit Assignment and Functional Coordination for Joint Text-to-Video Post-Training",
      links: [{
        name: "Paper",
        href: "https://arxiv.org/abs/2610.18142"
      }],
      imgsrc: FLOWCRED,
      showFullImage: true,
      authors: ["Mingxuan Zhu", "Yanwei Huang", "Shiyuan Liu", "Xinzhi Zhang", "Shujie Li", "Yuanxing Zhang", "Lu Chen"],
      venue: "ICLR",
      venue_full: "ICLR 2027",
    },
  ],
  "2026": [
    {
      title: "Behind Video Generation: Observations and Insights on Multimodal Understanding from Kling",
      links: [{
        name: "Paper",
        href: "https://arxiv.org/abs/2611.04916"
      }, {
        name: "HuggingFace",
        href: "https://huggingface.co/papers/2611.04916"
      }, {
        name: "Project Page",
        href: "https://klingai.com/app"
      }],
      imgsrc: KLING,
      authors: ["Kling Team"],
      author_note: " (Core Contributor)",
      venue: "Tech Report",
      venue_full: "Technical Report",
    },
    {
      title: "MASIF: Implicit Failures for Process Observability in Multi-Agent Systems",
      links: [{
        name: "Paper",
        href: "https://arxiv.org/abs/2610.25852"
      }, {
        name: "GitHub",
        href: "https://github.com/Ais0n/MASIF.git"
      }],
      imgsrc: MASIF,
      authors: ["Yanwei Huang", "Arpit Narechania", "Atanu Sinha"],
      venue: "arXiv",
      venue_full: "arXiv preprint (under review)",
    },
    {
      title: "SkillPE: Creativity-Oriented Cinematic Skill Evolution for Text-to-Video Prompt Engineering",
      links: [{
        name: "Paper",
        href: "https://arxiv.org/abs/2609.34335"
      }, {
        name: "GitHub",
        href: "https://github.com/Ais0n/SkillPE"
      }, {
        name: "Project Page",
        href: "https://yhuang.top/spe_webpage/"
      }],
      imgsrc: SPE,
      authors: ["Yanwei Huang", "Mingxuan Zhu", "Shujie Li", "Shiyuan Liu", "Yuanxing Zhang", "Arpit Narechania"],
      venue: "arXiv",
      venue_full: "arXiv preprint (under review)",
      note: "test",
    },
    {
      title: "PuzzleClone: A DSL-Powered Framework for Synthesizing Verifiable Data",
      links: [{
        name: "Paper",
        href: "https://aclanthology.org/2026.findings-acl.1669/"
      }, {
        name: "Project Page",
        href: "https://puzzleclone.github.io/PuzzleClone/tutorial/"
      }, {
        name: "GitHub",
        href: "https://github.com/HiThink-Research/PuzzleClone"
      }, {
        name: "Benchmark",
        href: "https://github.com/puzzleClone/PuzzleCloneData/"
      }, {
        name: "HuggingFace",
        href: "https://huggingface.co/datasets/hithink-ai/PuzzleClone"
      }, {
        name: "API Docs",
        href: "https://puzzleclone.github.io/PuzzleClone/api/index.html"
      }, {
        name: "Evaluation Toolkit",
        href: "https://github.com/puzzleclone/PolyhedronEvaluator"
      }],
      imgsrc: PC,
      authors: ["Kai Xiong*", "Yanwei Huang*", "Rongjunchen Zhang", "Kun Chen", "Haipang Wu"],
      venue: "ACL",
      venue_full: "ACL 2026 Findings",
      note: "* Equal contribution",
    },
    {
      "title": "Facilitating Proactive and Reactive Guidance for Decision Making on the Web: A Design Probe with WebSeek",
      "links": [{
        name: "Paper",
        href: "https://doi.org/10.1145/3772318.3791945"
      }, {
        name: "GitHub",
        href: "https://github.com/datavisards/WebSeek"
      }, {
        name: "Video",
        href: "https://youtu.be/5ek7epCwbBc"
      }, {
        name: "System",
        href: "https://chromewebstore.google.com/detail/webseek/bmmfomheomfealmdjhobphnobadlgdga?hl=en-US&utm_source=ext_sidebar"
      }],
      imgsrc: WS,
      authors: ["Yanwei Huang", "Arpit Narechania"],
      venue: "ACM CHI",
      venue_full: "CHI 2026",
      note: "to appear",
    },
    {
      "title": "Vipera: Blending Visual and LLM-Driven Guidance for Systematic Auditing of Text-to-Image Generative AI",
      "links": [{
        name: "Paper",
        href: "https://doi.org/10.1145/3772318.3791942"
      }, {
        name: "GitHub",
        href: "https://github.com/Ais0n/Vipera"
      }, {
        name: "Video",
        href: "https://youtu.be/eNQZEP3psXs"
      }, {
        name: "System",
        href: "http://191host013.mobilenet.cse.ust.hk/vipera/"
      }],
      imgsrc: VP,
      authors: ["Yanwei Huang", "Wesley Hanwen Deng", "Sijia Xiao", "Motahhare Eslami", "Jason I. Hong", "Arpit Narechania", "Adam Perer"],
      venue: "ACM CHI",
      venue_full: "CHI 2026",
      note: "to appear",
    },
    {
      "title": "Cerebra: Aligning Implicit Knowledge in Interactive SQL Authoring",
      "links": [{
        name: "Paper",
        href: "https://dl.acm.org/doi/10.1145/3772318.3790974"
      }, {
        name: "GitHub",
        href: "https://github.com/zjuidg/CHI26-Cerebra"
      }],
      imgsrc: CE,
      authors: ["Yunfan Zhou", "Qiming Shi", "Zhongsu Luo", "Xiwen Cai", "Yanwei Huang", "Dae Hyun Kim", "Di Weng", "Yingcai Wu"],
      venue: "ACM CHI",
      venue_full: "CHI 2026",
      note: "to appear",
    },
    {
      "title": "KEditVis: A Visual Analytics System for Knowledge Editing of Large Language Models",
      "links": [{
        name: "Paper",
        href: "https://ieeexplore.ieee.org/document/11523566"
      }, {
        name: "PDF",
        href: "https://yhuang.top/pdf/visualke.pdf"
      }, {
        name: "Appendix",
        href: "https://dwe.ng/pdf/keditvis_appendix.pdf"
      }],
      imgsrc: KV,
      authors: ["Zhenning Chen", "Hanbei Zhan", "Yanwei Huang", "Xin Wu", "Dazhen Deng", "Di Weng", "Yingcai Wu"],
      venue: "IEEE TVCG",
      venue_full: "IEEE TVCG 2026",
      note: "test",
    },
  ],
  "2025": [
    {
      title: "Vipera: Towards Systematic Auditing of Generative Text-to-Image Models at Scale",
      links: [{
        name: "Paper",
        href: "https://dl.acm.org/doi/10.1145/3706599.3719757"
      }, {
        name: "PDF",
        href: "https://yhuang.top/pdf/chi25_Vipera.pdf"
      }, {
        name: "Video",
        href: "https://www.youtube.com/watch?v=TeteImSceMU"
      }, {
        name: "Poster",
        href: "https://yhuang.top/pdf/vipera_poster.pdf"
      }, {
        name: "System",
        href: "https://vipera-latest.vercel.app/decoupled"
      }],
      imgsrc: VP,
      authors: ["Yanwei Huang", "Wesley Hanwen Deng", "Sijia Xiao", "Motahhare Eslami", "Jason I. Hong", "Adam Perer"],
      venue: "ACM CHI",
      venue_full: "CHI Late-Breaking Work 2025",
      note: "test",
    },
    {
      title: "StructVizor: Interactive Profiling of Semi-Structured Textual Data",
      links: [{
        name: "Paper",
        href: "https://dl.acm.org/doi/10.1145/3706598.3713484"
      }, {
        name: "PDF",
        href: "https://yhuang.top/pdf/chi25_Structvizor.pdf"
      }, {
        name: "Video",
        href: "https://www.youtube.com/watch?v=f5iUhyCGEvs"
      }],
      imgsrc: SV,
      authors: ["Yanwei Huang", "Yan Miao", "Di Weng", "Adam Perer", "Yingcai Wu"],
      venue: "ACM CHI",
      venue_full: "CHI 2025",
      note: "test",
    },
    {
      title: "RidgeBuilder: Interactive Authoring of Expressive Ridgeline Plots",
      links: [{
        name: "Paper",
        href: "https://dl.acm.org/doi/10.1145/3706598.3714209"
      }, {
        name: "PDF",
        href: "https://yhuang.top/pdf/chi25_Ridgebuilder.pdf"
      }, {
        name: "GitHub",
        href: "https://github.com/RidgeBuilder/RidgeBuilder"
      }, {
        name: "Video",
        href: "https://www.youtube.com/watch?v=_HfTTutGDkU"
      }, {
        name: "System",
        href: "https://ridgebuilder.github.io/RidgeBuilder/",
      }],
      imgsrc: RB,
      authors: ["Shuhan Liu", "Yangtian Liu", "Junxin Li", "Yanwei Huang", "Yue Shangguan", "Zikun Deng", "Di Weng", "Yingcai Wu"],
      venue: "ACM CHI",
      venue_full: "CHI 2025",
      note: "test",
    },
    {
      title: "Xavier: Toward Better Coding Assistance in Authoring Tabular Data Wrangling Scripts",
      links: [{
        name: "Paper",
        href: "https://dl.acm.org/doi/10.1145/3706598.3714239"
      }, {
        name: "PDF",
        href: "https://yhuang.top/pdf/chi25_Xavier.pdf"
      }, {
        name: "GitHub",
        href: "https://github.com/CHI25-Xavier/Xavier"
      }, {
        name: "Video",
        href: "https://www.youtube.com/watch?v=6gVhyZO8ys4"
      }],
      imgsrc: XV,
      authors: ["Yunfan Zhou", "Xiwen Cai", "Qiming Shi", "Yanwei Huang", "Haotian Li", "Huamin Qu", "Di Weng", "Yingcai Wu"],
      venue: "ACM CHI",
      venue_full: "CHI 2025",
      note: "test",
    }
  ],
  "2024": [{
    title: "Table Illustrator: Puzzle-Based Interactive Authoring of Plain Tables",
    links: [{
      name: "Paper",
      href: "https://dl.acm.org/doi/10.1145/3613904.3642415"
    }, {
      name: "PDF",
      href: "https://yhuang.top/pdf/chi24_Table_Illustrator.pdf"
    }, {
      name: "GitHub",
      href: "https://github.com/Ais0n/tableshop"
    }, {
      name: "Video",
      href: "https://www.youtube.com/watch?v=OrFKL5-Fc1Y"
    }, {
      name: "System",
      href: "https://yhuang.top/tableshop/",
    }],
    imgsrc: TI,
    authors: ["Yanwei Huang", "Yurun Yang", "Xinhuan Shu", "Ran Chen", "Di Weng", "Yingcai Wu"],
    venue: "ACM CHI",
    venue_full: "CHI 2024",
    note: "test",
  }],
  "2023": [{
    title: "Interactive Table Synthesis with Natural Language",
    links: [{
      name: "Paper",
      href: "https://ieeexplore.ieee.org/document/10304286"
    }, {
      name: "PDF",
      href: "https://yhuang.top/pdf/tvcg_nl2rigel.pdf"
    }, {
      name: "Video",
      href: "https://www.youtube.com/watch?v=qjjKAykyDZU"
    }],
    imgsrc: NL2Rigel,
    authors: ["Yanwei Huang", "Yunfan Zhou", "Ran Chen", "Changhao Pan", "Xinhuan Shu", "Di Weng", "Yingcai Wu"],
    venue: "IEEE TVCG",
    venue_full: "IEEE TVCG 2023",
    note: "test",
  }],
  "2022": [{
    title: "Rigel: Transforming Tabular Data by Declarative Mapping",
    links: [{
      name: "Paper",
      href: "https://ieeexplore.ieee.org/document/9908529"
    }, {
      name: "PDF",
      href: "https://yhuang.top/pdf/rigel.pdf"
    }, {
      name: "GitHub",
      href: "https://github.com/rigel-js/rigel-system",
    }, {
      name: "Video",
      href: "https://youtu.be/fvM_W-1n7N4?si=2BoDyGzgakzS9BB9"
    }, {
      name: "System",
      href: "https://rigel-system.github.io/rigel-system",
    }],
    imgsrc: Rigel,
    authors: ["Ran Chen", "Di Weng", "Yanwei Huang", "Xinhuan Shu", "Jiayi Zhou", "Guodao Sun", " Yingcai Wu"],
    venue: "IEEE VIS",
    venue_full: "IEEE VIS 2022",
    note: "test",
  }, {
    title: "One Fuzzing Strategy to Rule Them All",
    links: [{
      name: "Paper",
      href: "https://ieeexplore.ieee.org/document/9794101"
    }, {
      name: "PDF",
      href: "https://yhuang.top/pdf/icse22-main-1314.pdf"
    }],
    imgsrc: Havoc,
    authors: ["Mingyuan Wu", "Ling Jiang", "Jiahong Xiang", "Yanwei Huang", "Heming Cui", "Lingming Zhang", "Yuqun Zhang"],
    venue: "ICSE",
    venue_full: "ICSE 2022",
  }]
});
const _years = Object.keys(publications.value).sort(function (a, b) {
  if (typeof (a) === 'string' && typeof (b) === 'string') {
    return b.localeCompare(a);
  }
  return b - a;
});
const news = [{
  msg: "I will be presenting WebSeek at GBA Pre-CHI 2026 @Shenzhen on Mar 21. Both WebSeek and PuzzleClone will be presented at CHI 2026 @Barcelona on April 16-17.",
  time: "Mar 2026",
},
{
  msg: "Our paper PuzzleClone is accepted by ACL 2026!",
  time: "Mar 2026",
},
{
  msg: "Three papers, WebSeek, Vipera, and Cerebra, are accepted by ACM CHI 2026!",
  time: "Jan 2026",
},
{
  msg: "Happy to start my Ph.D. journey at HKUST, working with Prof. Arpit Narechania!",
  time: "Aug 2025",
},
{
  msg: "I received the Master's degree in Computer Science from ZJU. Many thanks to my advisors Prof. Yingcai Wu and Prof. Di Weng for their great support and guidance!",
  time: "Mar 2025",
}, {
  msg: "I'll present StructVizor in CHI'25 at Yokohama on April 29, 2025.",
  time: "Mar 2025",
}, {
  msg: "Three full papers and one late-breaking work have been accepted by ACM CHI 2025! See you in Yokohama!",
  time: "Jan 2025",
}, {
  msg: "Serving as a student volunteer in UIST'24 at Pittsburgh! Please say hi if you are there!",
  time: "Oct 2024",
}, {
  msg: "I'm thrilled to spend this summer and fall as a visiting scholar in CMU Data Interaction Group. Hello Pittsburgh!",
  time: "Jul 2024",
}, {
  msg: "I'll present Table Illustrator in CHI'24 at Honolulu on May 13, 2024.",
  time: "Mar 2024",
}, {
  msg: "One paper is accepted by IEEE TVCG! Great thanks to all collaborators!",
  time: "Oct 2023",
}, {
  msg: "I obtained my B.E. degree at ZJU.",
  time: "Sept 2022",
}, {
  msg: "One paper is accepted by IEEE VIS 2022.",
  time: "Jun 2022",
}]

const badgeColor = {
  "ICLR": '#2563a6',
  "ACM CHI": '#018571',
  "IEEE TVCG": '#006400',
  "IEEE VIS": '#108ee9',
  "ICSE": '#756bb1',
  "PacificVis": '#76153c',
  "ACL": '#4c72b0',
  "arXiv": '#b31b1b',
 "Tech Report": '#a87932',
}
</script>


<template>
  <!-- <div class="header">Header</div> -->
  <div class="mainContent">
    <div class="container">
      <div class="columns">
        <div class="column c1 column-left is-full-mobile is-4-tablet is-4-desktop is-3-widescreen">
          <div class="card">
            <a-avatar :size="150" :src="me" style="margin-bottom: 10px;"></a-avatar>
            <div class="title is-4" style="font-weight: bold; margin: 0" title="Pronounced as /Ian-Weigh/"> Yanwei Huang
            </div>
            <div> Ph.D. Student, HKUST </div>
            <div> Hong Kong S.A.R., China </div>
            <a-button href="https://github.com/Ais0n" style="border:none" aria-label="GitHub">
              <template #icon>
                <GithubOutlined />
              </template>
            </a-button>
            <a-button href="https://twitter.com/Yanwei6161" style="border:none" aria-label="Twitter">
              <template #icon>
                <TwitterOutlined />
              </template>
            </a-button>
            <a-button href="mailto:yanwei.huang AT connect AT ust AT hk" style="border:none" aria-label="Email">
              <template #icon>
                <MailOutlined />
              </template>
            </a-button>
            <a-button href="https://www.linkedin.com/in/yanwei-huang-b404552aa/" style="border:none" aria-label="LinkedIn">
              <template #icon>
                <LinkedinOutlined />
              </template>
            </a-button>
          </div>
          <div class="card" style="text-align: left;">
            <div class="title is-3">News</div>
            <ul class="newsList">
              <li v-for="(item, index) in news">
                <span style="font-weight: bold;">{{ item.time }}</span>
                <span> - {{ item.msg }} </span>
              </li>
            </ul>
          </div>
        </div>
        <div class="column c2 column-right is-full-mobile is-8-tablet is-8-desktop is-9-widescreen">
          <div class="card" style="text-align: left;">
            <div class="title is-3">About Me</div>
            <p class="paragraph">
              I am a Ph.D. student at <a href="https://hkust.edu.hk/">HKUST</a>, working with <a href="https://narechania.com/">Prof. Arpit Narechania</a>. My research broadly focuses on the design, optimization, and application of agentic AI systems. I also love exploring the intersection of AI, HCI, and Data Science, with a focus on designing algorithms, benchmarks, and interactive systems that enhances human-AI collaboration.
            </p>
            <p class="paragraph">
              Previously, I obtained my Master's and Bachelor's degree in Computer Science from <a href="https://www.zju.edu.cn/english/">Zhejiang University</a>, where I worked closely with <a href="https://ycwu.org">Yingcai Wu</a>, <a href="https://dwe.ng/">Di Weng</a>, <a href="https://shuxinhuan.github.io/#about">Xinhuan Shu</a>, and other exceptional colleagues. I was also a visiting scholar of <a href="https://www.cmu.edu/">CMU</a>, working on research projects on visual auditing of generative models with <a href="https://perer.org">Prof. Adam Perer</a>, <a href="https://www.motahhare.com/">Prof. Motahhare Eslami</a>, and <a href="https://www.cs.cmu.edu/~jasonh/">Prof. Jason Hong</a>.
            </p>
            <p class="paragraph">
              My CV is available <a href="https://yhuang.top/pdf/yanwei_CV.pdf">here</a>.
            </p>
            <br />
            <div class="title is-3">
              Research
              <span style="font-size: 0.4em;">(*: equal contribution)</span>
            </div>
            <div v-for="(year, _i) in _years">
              <div class="title is-4" style="margin-top: 15px"> {{ year }} </div>
              <div v-for="(item, index) in publications[year]" class="articleItem">
                <div v-if="item.imgsrc" class="articleImgContainer">
                  <a-badge-ribbon :text="item.venue"
                    :color="item.venue && badgeColor[item.venue] ? badgeColor[item.venue] : 'grey'"
                    style="padding: 0 15px;">
                    <img class="articleImg" :class="{ 'articleImg--full': item.showFullImage }"
                      :src="item.imgsrc" :alt="item.title" />
                  </a-badge-ribbon>
                </div>
                <div class="articleDescription" :class="{ 'articleDescription--full': !item.imgsrc }">
                  <div class="title is-5" style="font-weight: bold;"> {{ item.title }} </div>
                  <div style="margin-bottom: 3px">
                    <span v-for="(author, i) in item.authors"
                      :class="{ 'authorHighlighted': author.startsWith('Yanwei Huang') }"> {{
                        i != 0 ? ', ' + author: author }} </span>
                    <strong v-if="item.author_note">{{ item.author_note }}</strong>
                  </div>
                  <div style="font-style: italic;">
                    <span> {{ item.venue_full }} </span>
                  </div>
                  <div style="margin-top: 5px">
                    <a-tag v-for="(lnk, i) in item.links">
                      <a :class="{ 'disabled-link': lnk.href == '' }" :href="lnk.href"> {{ lnk.name }} </a>
                    </a-tag>
                  </div>
                </div>
              </div>
            </div>
            <br />
            <div class="title is-3">Interns</div>
            <ul style="line-height: 1.5em">
              <li><span style="font-weight: bold;">2026-present,</span> Research Intern @<a
                  href="https://kling.ai/">Kling AI</a>
              </li>
              <li><span style="font-weight: bold;">2025.3-2025.8,</span> Research Intern @<a
                  href="https://www.hithink.com/about.html">HiThink Research</a>
              </li>
              <li><span style="font-weight: bold;">2024.7-2024.12,</span> Visiting Scholar @<a
                  href="https://hcii.cmu.edu/">CMU HCII</a>
                <ul>
                  <li style="font-size: 13px;">I am happy to work with <a href="https://perer.org/">Prof. Adam
                      Perer</a>, <a href="https://www.cs.cmu.edu/~jasonh/">Prof. Jason Hong</a>, and many other
                    wonderful colleagues in
                    Pittsburgh.</li>
                </ul>
              </li>
              <li><span style="font-weight: bold;">2021.7-2021.9,</span> Research Assistant @<a
                  href="https://www.sustech.edu.cn/en/">SUSTech</a> (and remotely with <a
                  href="https://illinois.edu/">UIUC</a>)
                <ul>
                  <li style="font-size: 13px;">I was lucky to work closely with <a
                      href="https://lingming.cs.illinois.edu/">Prof. Lingming Zhang</a> and <a
                      href="https://zhangyuqun.github.io/">Prof. Yuqun Zhang</a>.</li>
                </ul>
              </li>
              <li><span style="font-weight: bold;">2021.2-2021.6,</span> Frontend Engineer @<a
                  href="https://www.bytedance.com/en/">ByteDance Inc.</a></li>
            </ul>
            <br />
            <div class="title is-3">Awards</div>
            <ul style="line-height: 1.5em">
              <li><span style="font-weight: bold;">2025,</span> Outstanding Reviewer of CHI 2025 and CHI 2026 </li>
              <li><span style="font-weight: bold;">2024,</span> National Scholarship </li>
              <li><span style="font-weight: bold;">2023-2024,</span> Outstanding Graduate Student of ZJU (Top 10%) </li>
              <li><span style="font-weight: bold;">2022,</span> Yongping Scholarship (ZJU, Top 1%) </li>
              <li><span style="font-weight: bold;">2019-2022,</span> University Scholarships of ZJU </li>
              <li><span style="font-weight: bold;">2019, </span> China Collegiate Programming Contest, Bronze Medal
              </li>
            </ul>
            <br />
            <div class="title is-3">Teaching</div>
            <ul style="line-height: 1.5em">
              <li><span style="font-weight: bold;">Spring 2026,</span> "Introduction to Python Programming", teaching assistant (~1000 students) </li>
              <li><span style="font-weight: bold;">Fall 2023,</span> "C Programming", provided guidance on lab projects
                (~120
                students) </li>
              <li><span style="font-weight: bold;">Fall 2022-Spring 2024,</span> "Seminars for Mixed-class Students",
                organized bi-weekly academic seminars (~600 students) </li>
            </ul>
            <br />
            <div class="title is-3">Services</div>
            <ul style="line-height: 1.5em">
              <li><span style="font-weight: bold;">2024-present, </span>Reviewer for AAAI, IEEE VIS, IEEE PacificVis Journal
                Track,
                ACM CHI, ACM DIS, ChinaVIS </li>
              <li><span style="font-weight: bold;">2024, </span>Student volunteer for UIST'24 </li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </div>
  <div class="footer">
    Copyright @Yanwei Huang. Last updated on Sep 29, 2026.
    <img src="https://visitor-badge.laobi.icu/badge?page_id=ais0n.homepage" alt="visitor badge" style="width: 0; height: 0;"/>
  </div>
</template>

<style scoped>
.header {
  background-color: #fff;
  height: 50px;
  width: 100%;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
}

.footer {
  display: flex;
  min-height: 50px;
  align-items: center;
  justify-content: center;
  padding: 0 1.5rem;
  background-color: #f7f7f7;
  color: #6b6b6b;
  font-size: 0.85rem;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
}

.mainContent {
  box-sizing: border-box;
  /* height: 100%; */
  background-color: #f7f7f7;
  padding: 3rem 1.5rem;
}

/* .columns {
  display: flex;
} */

.c1 {
  /* border: 1px solid; */
  order: 1 !important;
}

.c2 {
  /* border: 1px solid; */
  order: 2 !important;
}

.title {
  margin-bottom: 7px;
}

.articleItem {
  display: flex;
  margin-bottom: 7px;
}

.articleImgContainer {
  width: 30%;
  padding: 5px 15px;
  position: relative;
}

.articleImg {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
  border-radius: 4px;
  border: 1px solid #e8e8e8;
  background-color: #fafafa;
}

.articleImg--full {
  aspect-ratio: auto;
  padding-top: 34px; /* Keep the venue ribbon above the diagram. */
  background-color: #fff;
}

.articleDescription {
  width: 70%;
  padding: 5px 15px;
}

.articleDescription--full {
  width: 100%;
}

.newsList {
  line-height: 1.5em;
  padding-left: 1.25em;
}

.newsList li {
  margin-bottom: 12px;
}

.authorHighlighted {
  font-weight: bold;
}

.disabled-link {
  color: gray;
  cursor: not-allowed;
  /* pointer-events: none; */
  text-decoration: none;
}

@media (max-width: 600px) {
  .articleItem {
    flex-direction: column;
  }
  .articleImgContainer,
  .articleDescription {
    width: 100%;
    padding: 5px 0;
  }
  .mainContent {
    padding: 1.5rem 0.75rem;
  }
}
</style>
