# Middle School Complementary Courses: hand-off note

Middle School Complementary Courses (Alberta junior high optional courses) was built from the High School English project chat on 23 Oct 2026.

## Where it lives
- Teacher site: https://middlecomplementary.millardmiddleschoolmaths.live/ (students: /student; /teacher goes to the shared portal)
- GitHub: 02041985/Middle-School-Complementary-Courses (push to main deploys)
- Vercel: project middleschool-complementary, team MWIC
- Supabase: engine-crew-planner (shared). App key `complementary_ms`; classes have subject 'complementary_ms', grade 7–9 and the course key in `course`; lesson keys look like FSL8.A1_0; teacher documents use the mcc: prefix. In the portal the courses are listed under Fine Arts, CTF, Outdoor Education and Ethics, and Languages, and teachers tick each course separately.

## What's in it
- 31 courses: Art, Drama, General Music, Instrumental Music, CTF, CTF Communication, Environmental and Outdoor Education, French (FSL nine-year), Spanish Language and Culture and Chinese (Mandarin) Language and Culture, each in Grades 7, 8 and 9, plus one Ethics course (offered in Grade 7, 8 or 9; filed under Grade 9 in course pickers).
- 124 outcomes (four units per course), paraphrased from the Alberta programs of study, each tagged with the program's components. Analysis rolls up by subject.
- 28 built-in lessons: the first lesson of every course. Teachers write the rest with "Generate lesson". Language lessons give target-language text with English support; Mandarin uses simplified characters with pinyin and tone marks.
- Not included: Religious Studies, Knowledge and Employability courses and locally developed courses (no provincial program), and other languages (German, Ukrainian, Cree, Blackfoot and others), which can be added the same way.

## Source
`source/parts/*.js` are concatenated into `source/data.js` (one part per subject group). Lesson sources are in `source/src/`.

## Still to do by the owner
- Vercel → middleschool-complementary → Environment Variables: ANTHROPIC_API_KEY and GRADER_SECRET are set. If `/api/health` shows `"accepted":false`, the key has been revoked or mistyped: paste a new one and redeploy.
- Supabase → Authentication → URL Configuration: add https://middlecomplementary.millardmiddleschoolmaths.live/** to Redirect URLs.

## CTF Communication (added 10 Nov 2026)
- Three courses, COM7, COM8 and COM9 ("CTF Communication 7–9"), for the CTF Communication cluster (Communication Technology, Design Studies, Fashion Studies). They use the CTF subject (same reference card, assessment form and organizing ideas C.1–C.7) and appear after CTF 9 in course pickers.
  - COM7: purpose and audience, photography and composition, appraising visual messages, portfolio and communication careers.
  - COM8: design brief and mood board, logos, typography, layout and image rights, critique and audience testing, client presentation and design careers.
  - COM9: pitch, script and storyboard, filming, audio and editing, media literacy and test screening, responsible publishing and CTS pathways.
- All 36 lessons are built in. Lesson sources are `source/src/com7a.txt` to `com9d.txt` (same format as the other lesson sources).
- Course keys COM7–9 are accepted by `api/_auth.js` and labelled in `js/student.js`. Teachers get them by ticking "CTF Communication 7/8/9" in the teacher portal (middleschoolmaths repo).
