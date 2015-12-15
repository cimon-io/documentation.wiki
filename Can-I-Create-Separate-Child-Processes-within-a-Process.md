# Can I Create Separate Child Processes within a Process

No. It is impossible to create to separate child processes, and make one of them refer to another.

Cimon supports Foreman that allows you to run run several processes within your application.

    <ol>
    <li>You should have a Procfile in your project root directory.</li>
    <li> Make sure you have *foreman start* under the **cmd** entry in your process section.</li>
    <li> Request Foreman installation in the Services section.
    </ol>

     services
        rails:
           build:
             - gem install foreman
