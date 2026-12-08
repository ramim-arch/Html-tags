<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML A to Z Tags</title>
</head>

<body>

    <header>
        <h1>HTML A to Z Tag Demonstration</h1>
        <h2>HTML Learning Project</h2>
        <h3>Heading 3</h3>
        <h4>Heading 4</h4>
        <h5>Heading 5</h5>
        <h6>Heading 6</h6>
    </header>

    <nav>
        <a href="#text">Text</a>
        <a href="#lists">Lists</a>
        <a href="#media">Media</a>
        <a href="#tables">Tables</a>
        <a href="#forms">Forms</a>
    </nav>

    <main>

        <section id="text">
            <h2>1. Text Tags</h2>

            <p>Paragraph</p>
            <div>Division</div>
            <span>Span</span>
            <br>
            <hr>

            <b>Bold</b>
            <strong>Strong</strong>
            <i>Italic</i>
            <em>Emphasized</em>
            <u>Underline</u>
            <s>Strikethrough</s>
            <del>Deleted</del>
            <ins>Inserted</ins>
            <small>Small text</small>
            <mark>Highlighted</mark>
            <sub>Subscript</sub>
            <sup>Superscript</sup>

            <abbr title="HyperText Markup Language">HTML</abbr>
            <cite>Book Title</cite>
            <code>print("Hello")</code>
            <kbd>Ctrl + C</kbd>
            <samp>Output</samp>
            <var>x</var>
            <data value="101">Product 101</data>
            <time datetime="2026-12-08">December 8</time>

            <bdi>مرحبا</bdi>
            <bdo dir="rtl">Hello World</bdo>
            <wbr>

            <blockquote>Block quotation</blockquote>
            <q>Short quotation</q>
            <dfn>HTML</dfn>

            <pre>
Preformatted text
    Spaces are preserved
            </pre>

            <hgroup>
                <h2>HTML Learning</h2>
                <p>Learning HTML elements</p>
            </hgroup>
        </section>

        <section id="lists">
            <h2>2. List Tags</h2>

            <h3>Unordered List</h3>
            <ul>
                <li>HTML</li>
                <li>CSS</li>
                <li>JavaScript</li>
            </ul>

            <h3>Ordered List</h3>
            <ol>
                <li>First</li>
                <li>Second</li>
                <li>Third</li>
            </ol>

            <h3>Description List</h3>
            <dl>
                <dt>HTML</dt>
                <dd>HyperText Markup Language</dd>
            </dl>

            <menu>
                <li>Home</li>
                <li>About</li>
            </menu>
        </section>

        <section id="media">
            <h2>3. Image and Media Tags</h2>

            <img src="image.jpg" alt="Example Image"
                 width="200">

            <figure>
                <img src="image.jpg" alt="Example">
                <figcaption>Image Caption</figcaption>
            </figure>

            <picture>
                <source srcset="image.jpg" type="image/jpeg">
                <img src="image.jpg" alt="Picture example">
            </picture>

            <h3>Audio</h3>
            <audio controls>
                <source src="audio.mp3" type="audio/mpeg">
            </audio>

            <h3>Video</h3>
            <video width="300" controls>
                <source src="video.mp4" type="video/mp4">
                <track src="subtitles.vtt"
                       kind="subtitles"
                       srclang="en"
                       label="English">
            </video>

            <h3>Image Map</h3>
            <img src="image.jpg" usemap="#myMap" alt="Map image">

            <map name="myMap">
                <area shape="rect"
                      coords="0,0,100,100"
                      href="https://example.com"
                      alt="Example">
            </map>
        </section>

        <section id="tables">
            <h2>4. Table Tags</h2>

            <table border="1">
                <caption>Student Information</caption>

                <colgroup>
                    <col>
                    <col>
                </colgroup>

                <thead>
                    <tr>
                        <th>Name</th>
                        <th>Age</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <td>Rahim</td>
                        <td>18</td>
                    </tr>
                    <tr>
                        <td>Karim</td>
                        <td>20</td>
                    </tr>
                </tbody>

                <tfoot>
                    <tr>
                        <td colspan="2">Total: 2 Students</td>
                    </tr>
                </tfoot>
            </table>
        </section>

        <section id="forms">
            <h2>5. Form Tags</h2>

            <form action="#" method="get">

                <fieldset>
                    <legend>Registration Form</legend>

                    <label for="name">Name:</label>
                    <input type="text" id="name">
                    <br><br>

                    <label for="email">Email:</label>
                    <input type="email" id="email">
                    <br><br>

                    <label for="password">Password:</label>
                    <input type="password" id="password">
                    <br><br>

                    <label for="age">Age:</label>
                    <input type="number" id="age">
                    <br><br>

                    <label for="date">Date:</label>
                    <input type="date" id="date">
                    <br><br>

                    <label for="color">Color:</label>
                    <input type="color" id="color">
                    <br><br>

                    <label for="range">Range:</label>
                    <input type="range" id="range">
                    <br><br>

                    <label for="file">Upload:</label>
                    <input type="file" id="file">
                    <br><br>

                    <input type="checkbox" id="agree">
                    <label for="agree">I Agree</label>
                    <br><br>

                    <input type="radio" name="gender" id="male">
                    <label for="male">Male</label>

                    <input type="radio" name="gender" id="female">
                    <label for="female">Female</label>
                    <br><br>

                    <label for="country">Country:</label>
                    <select id="country">
                        <optgroup label="Asia">
                            <option>Bangladesh</option>
                            <option>India</option>
                        </optgroup>
                    </select>
                    <br><br>

                    <label for="suggestion">Suggestion:</label>
                    <input list="options" id="suggestion">

                    <datalist id="options">
                        <option value="HTML">
                        <option value="CSS">
                        <option value="JavaScript">
                    </datalist>
                    <br><br>

                    <textarea rows="4" cols="30"></textarea>
                    <br><br>

                    <button type="submit">Submit</button>
                    <button type="reset">Reset</button>

                    <output>Output example</output>

                </fieldset>
            </form>

            <h3>Progress</h3>
            <progress value="60" max="100"></progress>

            <h3>Meter</h3>
            <meter value="7" min="0" max="10"></meter>
        </section>

        <section>
            <h2>6. Semantic Tags</h2>

            <article>
                <h3>Article</h3>
                <p>This is an article.</p>
            </article>

            <aside>This is an aside.</aside>

            <address>
                Contact: example@email.com
            </address>

            <search>
                <form>
                    <input type="search" placeholder="Search">
                    <button type="submit">Search</button>
                </form>
            </search>
        </section>

        <section>
            <h2>7. Interactive Tags</h2>

            <details>
                <summary>Click Here</summary>
                <p>Hidden information.</p>
            </details>

            <dialog id="myDialog">
                <p>Hello! This is a dialog.</p>
                <button onclick="document.getElementById('myDialog').close()">
                    Close
                </button>
            </dialog>

            <button onclick="document.getElementById('myDialog').showModal()">
                Open Dialog
            </button>
        </section>

        <section>
            <h2>8. Embedded Content</h2>

            <iframe src="https://example.com"
                    width="300"
                    height="150"
                    title="Example website">
            </iframe>

            <embed src="example.pdf"
                   type="application/pdf"
                   width="300"
                   height="150">

            <object data="example.pdf"
                    type="application/pdf"
                    width="300"
                    height="150">
                PDF unavailable.
            </object>
        </section>

        <section>
            <h2>9. Graphics and Mathematics</h2>

            <canvas id="myCanvas" width="200" height="100">
                Canvas example
            </canvas>

            <svg width="200" height="100">
                <circle cx="50" cy="50" r="40" fill="blue"/>
            </svg>

            <math>
                <mfrac>
                    <mn>1</mn>
                    <mn>2</mn>
                </mfrac>
            </math>
        </section>

        <section>
            <h2>10. Web Components</h2>

            <template id="myTemplate">
                <p>Template content</p>
            </template>

            <slot name="message"></slot>
        </section>

    </main>

    <footer>
        <p>Copyright &copy; 2026 HTML Learning Project</p>
    </footer>

    <script>
        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        ctx.fillRect(10, 10, 100, 50);

        const template = document.getElementById("myTemplate");
        document.body.appendChild(
            template.content.cloneNode(true)
        );
    </script>

    <noscript>
        JavaScript is disabled in your browser.
    </noscript>

</body>
</html>
