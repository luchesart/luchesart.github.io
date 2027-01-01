# Latchezar P. Tomov

**Associate Professor of Computer Science** · [New Bulgarian University](https://fellows.nbu.bg/Default.asp?T_ID=6599&ptype=tinfo) · Sofia, Bulgaria

**[Academic homepage](https://luchesart.github.io/luchesart/)** · [ORCID](https://orcid.org/0000-0003-1902-6473) · [lptomov@nbu.bg](mailto:lptomov@nbu.bg)

<details>
<summary><strong>На български · Доц. д-р Лъчезар П. Томов</strong></summary>

Преподавам в департамент „Информатика“ на Нов български университет. Изследвам връзките между теорията на управлението, геометрията на полиномите и теорията на числата. Формализирам доказателства в Lean 4 и разработвам интерактивни лаборатории. С колеги и студенти работя и върху извличането на данни от медицински текстове на български.

**Какво може да промени един допълнителен период на изчакване?** При двоен интегратор и критерий MIACE само един период може да промени оптималното движение. Системата, която би спряла в целта за крайно време, вече може да я пресича безкрайно много пъти. Можете да изпробвате това в [лабораторията за предиктори][lab] и да проследите извода в [препринта][predictors].

### Избрани резултати и препринти

- **[Монотонно следене][miace].** Въведох критерия MIACE през 2003 г. За положителни каскади с известно чисто закъснение показвам, че всеки преходен процес, който достига долната граница на критерия, е монотонен. [Карта на доказателствата в Lean 4][map]
- **[Теорема на Сендов][sendov].** Ако всички корени на полином са в затворения единичен кръг, колко близо до всеки корен има нула на производната? Показвам как евентуален контрапример на оценката на Сендов би дал асимптотично устойчива дискретна система. [Интерактивна карта][sendov-map]
- **[Сложност на полиномиалните регулатори][degree].** Разглеждам представянията на *X* поредни четни числа като суми на две прости числа. За да огранича превишението на енергията над долната граница до порядък 1/*X*, е нужна степен, която расте само двойно логаритмично спрямо *X*. [Числени опити и Lean 4][degree-map]

### Отличия

- **[Награда за най-добър доклад на CSECS 2025][csecs]** за [съвместната ни работа][clinical] с Адриана Райкова и Емануил Марков. Изследвахме дали малки езикови модели могат да определят по анамнезата на пациента от колко време той има диабет.
- **[Първо място в конкурса на БАИТ „Дигитални новатори в образованието“ през 2022 г.][bait]** в категория „Практическа насоченост на преподаването по информационни технологии“. Тогава преподавах математика в НГДЕК и физика в ЧОУ „Томас Едисън“.

От 2015 до 2025 г. под мое ръководство в НБУ защитиха дипломните си работи 33 бакалаври и магистри.

[Лична страница на български](https://luchesart.github.io/luchesart/?lang=bg) · [Топологията в действие][topology] · [Верижният фонтан][chain]

</details>

**What difference can one extra sampling period make?** For a double integrator, waiting one more period before acting can change the optimal motion under the MIACE criterion. A system that would have stopped at its target in finite time may now cross it infinitely often. [Try the predictor lab][lab] or [read the preprint][predictors].

I use control theory to study problems in polynomial geometry and number theory. I formalize proofs in Lean 4 and build interactive labs to explore the results. I also work with colleagues and students on extracting information from Bulgarian medical records.

## Selected preprints and proofs

- **[MIACE and monotone tracking][miace].** I introduced MIACE in 2003 to measure tracking error together with the deviation of the control input from its steady value. For positive cascades with a known pure delay, I show that every response attaining the lower bound is monotone. [Lean 4 proof map][map]
- **[Sendov’s theorem][sendov].** For a polynomial with all zeros in the closed unit disk, I fix a simple zero and construct a matrix from the others. A violation of Sendov’s bound at that zero would make the associated discrete-time system asymptotically stable. [Explore the matrix and proof][sendov-map]
- **[Polynomial controller complexity][degree].** In a model of representations of even integers as sums of two primes, I derive a sharp threshold for the controller degree. For *X* consecutive even integers, the degree needed to keep excess energy of order 1/*X* grows only doubly logarithmically in *X*. [Experiments and Lean 4][degree-map]

## Awards

- **[Best Paper Award · CSECS 2025][csecs]** with Adriana Raykova and Emanuil Markov for [Fine-Tuning of Small LLMs for Medical Data Extraction][clinical]. We trained small language models to extract the duration of diabetes from clinical histories written in Bulgarian.
- **[First prize · BAIT Digital Innovators in Education 2022][bait]** for practical approaches to teaching information technology. I taught mathematics at the National School for Ancient Languages and Cultures and physics at Thomas Edison School in Sofia.

## Teaching

Between 2015 and 2025, I supervised 33 bachelor’s and master’s theses defended at NBU. Try these questions in the interactive labs.

- [Topology in Action][topology] — How many pieces will you get if you cut a Möbius strip along its centre line?
- [The chain fountain][chain] — How does the force at the end of a moving chain affect the height of its arch?

[lab]: https://luchesart.github.io/Internal-Stability-of-Predictors-v3/#lab
[predictors]: https://arxiv.org/abs/2612.06619
[miace]: https://arxiv.org/abs/2610.32401
[map]: https://luchesart.github.io/MIACE/MIACE_Proof_Map.html
[sendov]: https://arxiv.org/abs/2611.26766
[sendov-map]: https://luchesart.github.io/Sendov/
[degree]: https://arxiv.org/abs/2612.21130
[degree-map]: https://luchesart.github.io/How-Complex-Must-a-Polynomial-Controller-Be/index.html
[csecs]: https://csecs-conf.eai-conferences.org/2025/
[clinical]: https://doi.org/10.1007/978-3-032-33123-6_15
[bait]: https://www.bait.bg/novini/izvestni-sa-12-te-uchiteli-digitalni-novatori-v-konkursa-na-bait-za-2022-g/
[topology]: https://luchesart.github.io/Topology-in-Action-From-geometric-intuition-to-algebra-physics-and-control/
[chain]: https://luchesart.github.io/Chain-fountain/
