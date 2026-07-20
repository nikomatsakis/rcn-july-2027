class: center
name: title
count: false

# Battery Packs

## and the Maybe Mucho `std`

.p40[![Battery Pack Logo](./images/battery-pack-logo.png)]

.me[.grey[*by* **Nicholas Matsakis**]]
.left[.citation[View slides at `https://nikomatsakis.github.io/rcn-july-2026/`]]

---

# Battery Pack

```bash
> cargo bp add embedded
```

---

# My goal today

Sell you on battery packs?

---

# My goal today

~~Sell you on battery packs?~~ No.

Sell you on the *problem*

--

Sell you on *being part of the solution*

--

...actually, maybe I'm not here to *sell* you at all. 

---

# Problem, Part 1

> The crates to use are sort of undiscoverable. **There's a layer of tacit knowledge about what crates to use for specific things** that you kind of gather through experience and through difficulty. Everyone's doing all of their research.
> <br><br>
> -- Web developer and conference speaker working on developer frameworks

---

# Problem, Part 1 (cont'd)

> The tutorial uses `Result<Box<dyn Error>>` -- but nobody else does. Everybody uses `anyhow::Result`... I started off using the result thing but all the information I found has example code using anyhow. **It was a bit of a mismatch and I didn't know what I should do.**
> <br><br>
> -- Software engineer working on data science platforms

---

# Blessed.rs

.center[.p80[![Blessed](./images/blessed.rs.png)]]

---

# For users...

* `blessed.rs` is a great option, though I've found in practice many do not know it exists

---

# Problem, Part 2

Consistent, funded maintenance

--

Security

---

# Problem, Part 2

Consistent maintenance

--

*Diverse, sustainable* maintenance

--

Security

---

# Related problem

Who owns interop?

Embedded Working Group early established Hardware Abstraction Layers.

Networking hasn't had as much success, though `futures` crate comes close.

---

# The world I want to see

* Easy for users and companies alike to find suggestions for which crates to use
* Easy for companies to sponsor a set of crates that enjoy:
    * Funded maintenance and improvement
    * Consistent release and security policies
    * Vetted releases
    * Rich feature set

---

# The beneficial cycle

.abspos.top108.left74[Company tries Rust]

.abspos.top113.left307[
<svg style="width:150px;height:90px;overflow:visible;z-index:0;" viewBox="0 0 150 90">
  <defs><marker id="fw1" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" refX="9" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#555"/></marker></defs>
  <path fill="none" stroke="#555" stroke-width="3" d="M 4 14 H 112 Q 132 14 132 34 V 80" marker-end="url(#fw1)"/>
</svg>
]

.abspos.top200.left337[Company <3 Rust]

.abspos.top220.left546[
<svg style="width:160px;height:170px;overflow:visible;z-index:0;" viewBox="0 0 160 170">
  <defs><marker id="fw2" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" refX="9" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#555"/></marker></defs>
  <path fill="none" stroke="#555" stroke-width="3" d="M 5 5 C 120 25 155 95 110 165" marker-end="url(#fw2)"/>
</svg>
]

.abspos.top218.left639[Company sponsors]

.abspos.top394.left522[Rust + crates are<br>maintained, secure]

.abspos.top469.left294[
<svg style="width:250px;height:90px;overflow:visible;z-index:0;" viewBox="0 0 250 90">
  <defs><marker id="fw3" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" refX="9" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#555"/></marker></defs>
  <path fill="none" stroke="#555" stroke-width="3" d="M 245 8 Q 125 95 5 8" marker-end="url(#fw3)"/>
</svg>
]

.abspos.top533.left312[Company discusses,<br>funds improvements]

.abspos.top396.left176[Rust + crates<br>get better]

.abspos.top212.left206[
<svg style="width:130px;height:165px;overflow:visible;z-index:0;" viewBox="0 0 130 165">
  <defs><marker id="fw4" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" refX="9" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#555"/></marker></defs>
  <path fill="none" stroke="#555" stroke-width="3" d="M 10 160 C 0 80 45 20 120 8" marker-end="url(#fw4)"/>
</svg>
]

---

# My question to the group

Compelling? Do you think your company would sponsor?

How do you think we best get there?

What role can RCN play?
