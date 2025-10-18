# Bootstrap Accordion Example

This is a simple, responsive accordion component built with Bootstrap 4.6.2. It's designed to be easily customized and integrated into your projects.

## Features

*   Responsive design
*   Smooth collapse and expand animations
*   Easy to customize with CSS
*   Built with Bootstrap 4.6.2

## Usage

1.  **Include the CSS and JavaScript files in your HTML file.**

    You can either download the files and host them locally, or use the CDN links provided in the `accordian.html` file.

    ```html
    <!-- Bootstrap CSS -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css" integrity="sha384-xOolHFLEh07PJGoPkLv1IbcEPTNtaed2xpHsD9ESMhqIYd0nLMwNLD69Npy4HI+N" crossorigin="anonymous">

    <!-- Custom CSS -->
    <link rel="stylesheet" href="accordian.css">

    <!-- jQuery and Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js" integrity="sha384-Fy6S3B9q64WdZWQUiU+q4/2Lc9npb8tCaSX9FK7E8HnRr0Jz8D6OP9dO5Vg3Q9ct" crossorigin="anonymous"></script>
    ```

2.  **Copy the HTML structure from `accordian.html` into your project.**

    The accordion is built with the standard Bootstrap `accordion` and `card` classes. You can customize the content of the accordion by editing the `card-header` and `card-body` sections.

    ```html
    <div class="accordion" id="accordionExample">
        <div class="card">
            <div class="card-header job-info flex-nowrap d-flex justify-content-between py-3"
                id="headingOne" data-toggle="collapse" data-target="#collapseOne" aria-expanded="true"
                aria-controls="collapseOne">
                <div class="job-title">
                    Heading
                </div>

                <div class="location">
                    Sub Heading
                </div>
            </div>

            <div id="collapseOne" class="collapse" aria-labelledby="headingOne"
                data-parent="#accordionExample">

                <div class="card-body py-2">
                    <div class="job-desc">Lorem ipsum dolor sit amet...</div>
                </div>
            </div>
        </div>
    </div>
    ```

## Customization

You can customize the appearance of the accordion by editing the `accordian.css` file. The CSS is well-commented and easy to understand. You can change the colors, fonts, and other styles to match your project's design.
