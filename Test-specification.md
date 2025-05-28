<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h1>Test Specification</h1>
<p><em>Last edited by Filip Lönnqvist 3 minutes ago</em></p>
<h2>Test Specification for ToneTeam</h2>
<h3>Objective</h3>
<p>This document compiles all test specifications for the ToneTeam application. The tests ensure that the application's functionality meets the requirements from the product backlog.</p>
<h3>Standard Prerequisites</h3>
<ul>
<li><strong>Production Environment</strong>: All tests are performed against the application at cscloud8-13.lnu.se</li>
<li><strong>Web Browser</strong>: Firefox is recommended for testing</li>
<li><strong>User Status</strong>: Specified per test (logged in/logged out)</li>
</ul>
<h3>Overall Test Matrix</h3>
<h4>Manual Tests</h4>

Test ID | Functional Area | Backlog | Status
-- | -- | -- | --
TC1.1 | Piano - Display keys | #1 | ✅ Active
TC1.2 | Piano - Play tones | #1 | ✅ Active
TC1.3 | Piano - Real-time communication | #1 | ❌ Abandoned
TC1.4 | Piano - Sound control | #1 | ✅ Active
TC2.1 | Auth - Form display | #2 | ✅ Active
TC2.2 | Auth - Registration error messages | #2 | ✅ Active
TC2.3 | Auth - Login after registration | #2 | ✅ Active
TC2.4 | Auth - Login error messages | #2 | ✅ Active
TC.2.5 | Auth - Session management (functional) | #2 | ❌ Abandoned
TC2.6 | Auth - Logout | #2 | ✅ Active
TC5.1 | Lyrics - Create | #5 | ✅ Active
TC5.2 | Lyrics - Read | #5 | ✅ Active
TC5.3 | Lyrics - Edit | #5 | ✅ Active
TC5.4 | Lyrics - Delete | #5 | ✅ Active
TC5.5 | Lyrics - Download | #5 | ✅ Active
TC6.1 | UI - Visual feedback | #6 | ✅ Active
TC6.2 | UI - Response time | #6 | ✅ Active
TC7.1 | Security - Password info | #7 | ✅ Active
TC7.2 | Security - Confirmations | #7 | ✅ Active
TC7.3 | Security - Firebase Auth | #7 | ✅ Active
TC7.4 | Security - Session handling (non-functional) | #7 | ❌ Abandoned
TC10.1 | Database - Text storage | #10 | ✅ Active


<p><strong>TC2.3 - Login after registration</strong></p>
<p><em>Scenario</em>: User registers and logs in<br>
<em>Precondition</em>: Registration form is open</p>
<p>Test steps:</p>
<ol>
<li>Register with valid email and password (minimum 6 characters)</li>
<li>Log in with same credentials</li>
</ol>
<p>Expected:</p>
<ul>
<li>Registration succeeds with confirmation</li>
<li>Login redirects to piano page</li>
</ul>
<p><strong>TC2.4 - Error messages during login</strong></p>
<p><em>Scenario</em>: User attempts to log in with incorrect credentials<br>
<em>Precondition</em>: Login form is open</p>
<p>Test steps:</p>
<ol>
<li>Attempt login with unregistered email</li>
<li>Attempt login with wrong password</li>
</ol>
<p>Expected:</p>
<ul>
<li>Clear error message displays</li>
<li>No login occurs</li>
</ul>
<p><strong>TC2.6 - Logout from page</strong></p>
<p><em>Scenario</em>: User logs out<br>
<em>Precondition</em>: User is logged in</p>
<p>Test steps:</p>
<ol>
<li>Click the "Sign Out" button (bottom left)</li>
</ol>
<p>Expected:</p>
<ul>
<li>Redirect to landing page</li>
<li>User is logged out</li>
</ul>
<p><strong>TC7.1 - Password management information</strong></p>
<p><em>Scenario</em>: Firebase validation during registration<br>
<em>Precondition</em>: Registration form is open</p>
<p>Test steps:</p>
<ol>
<li>Attempt registration with password &lt; 6 characters</li>
</ol>
<p>Expected:</p>
<ul>
<li>Clear error message about minimum length</li>
<li>Firebase validation works</li>
</ul>
<p><strong>TC7.2 - Confirmation on registration</strong></p>
<p><em>Scenario</em>: User feedback during authentication<br>
<em>Precondition</em>: Use registration form</p>
<p>Test steps:</p>
<ol>
<li>Complete successful registration</li>
</ol>
<p>Expected:</p>
<ul>
<li>Visual confirmation on successful action</li>
<li>Clear feedback to user</li>
</ul>
<p><strong>TC7.3 - Secure authentication via Firebase</strong></p>
<p><em>Scenario</em>: Verify secure implementation<br>
<em>Precondition</em>: Developer tools open</p>
<p>Test steps:</p>
<ol>
<li>Open Network tab in developer tools</li>
<li>Perform login</li>
<li>Analyze network traffic</li>
</ol>
<p>Expected:</p>
<ul>
<li>Firebase Authentication is used</li>
<li>No passwords sent in plain text</li>
</ul>
<h4>📝 Lyrics Management</h4>
<p><strong>TC5.1 - Create text</strong></p>
<p><em>Scenario</em>: User creates new lyrics<br>
<em>Precondition</em>: User is logged in</p>
<p>Test steps:</p>
<ol>
<li>Click "NEW LYRICS" button</li>
<li>Enter title and content</li>
<li>Click "CREATE"</li>
</ol>
<p>Expected:</p>
<ul>
<li>Editor opens automatically</li>
<li>Text saves and appears in list</li>
</ul>
<p><strong>TC5.2 - Read text</strong></p>
<p><em>Scenario</em>: User opens saved text<br>
<em>Precondition</em>: At least one text exists</p>
<p>Test steps:</p>
<ol>
<li>Click on a text in the list on the left</li>
</ol>
<p>Expected:</p>
<ul>
<li>Text opens in editor</li>
<li>Title and content display correctly</li>
</ul>
<p><strong>TC5.3 - Edit text</strong></p>
<p><em>Scenario</em>: User modifies existing text<br>
<em>Precondition</em>: A text is open in editor</p>
<p>Test steps:</p>
<ol>
<li>Change title or content</li>
<li>Click "SAVE"</li>
<li>Switch to another text and back</li>
</ol>
<p>Expected:</p>
<ul>
<li>Changes are saved</li>
<li>Updated title appears in list</li>
</ul>
<p><strong>TC5.4 - Delete text</strong></p>
<p><em>Scenario</em>: User removes text<br>
<em>Precondition</em>: At least one text exists</p>
<p>Test steps:</p>
<ol>
<li>Hover over text in list</li>
<li>Click trash can icon</li>
<li>Confirm deletion</li>
</ol>
<p>Expected:</p>
<ul>
<li>Confirmation dialog: "Are you sure you want to delete this lyrics?"</li>
<li>Text disappears from list</li>
</ul>
<p><strong>TC5.5 - Download text</strong></p>
<p><em>Scenario</em>: User exports text<br>
<em>Precondition</em>: A text is open in editor</p>
<p>Test steps:</p>
<ol>
<li>Click "DOWNLOAD" button</li>
</ol>
<p>Expected:</p>
<ul>
<li>Text downloads as .txt file</li>
<li>Filename based on text title</li>
</ul>
<p><strong>TC10.1 - Save texts between sessions</strong></p>
<p><em>Scenario</em>: Check database storage<br>
<em>Precondition</em>: User has created texts</p>
<p>Test steps:</p>
<ol>
<li>Create new text</li>
<li>Log out and in again</li>
</ol>
<p>Expected:</p>
<ul>
<li>All texts remain after logout</li>
</ul>
<h4>🎨 Visual Feedback &amp; Performance</h4>
<p><strong>TC6.1 - Visual feedback on key press</strong></p>
<p><em>Scenario</em>: Piano keys provide visual response<br>
<em>Precondition</em>: User is logged in</p>
<p>Test steps:</p>
<ol>
<li>Press piano keys (mouse or keyboard)</li>
</ol>
<p>Expected:</p>
<ul>
<li>Keys change color/shadow when pressed</li>
<li>Consistent feedback for all keys</li>
</ul>
<p><strong>TC6.2 - Piano response time</strong></p>
<p><em>Scenario</em>: Check performance<br>
<em>Precondition</em>: User is logged in</p>
<p>Test steps:</p>
<ol>
<li>Play rapidly on multiple keys</li>
<li>Note any delay</li>
</ol>
<p>Expected:</p>
<ul>
<li>No noticeable delay</li>
<li>Consistent performance over time</li>
</ul>
<h3>Automated Test Cases</h3>
<h4>🤖 Unit Tests (Jest)</h4>
<p><strong>AT1.1-AT1.2 - Email validation</strong></p>
<p>Tests: isValidEmail function</p>
<pre><code class="language-bash">npm run test
</code></pre>
<p>Test cases:</p>
<ul>
<li>Accepts: test@example.com, user.name@domain.com</li>
<li>Rejects: empty string, email without @, email without domain</li>
</ul>
<p><strong>AT2.1-AT2.3 - Login validation</strong></p>
<p>Tests: validateLogin function</p>
<p>Test cases:</p>
<ul>
<li>Accepts valid email + password</li>
<li>Rejects invalid email with correct error message</li>
<li>Rejects empty password with correct error message</li>
</ul>
<h3>Appendix</h3>
<h4>❌ Abandoned Tests</h4>
<p><strong>TC1.3 - Real-time communication for piano</strong></p>
<p><em>Status</em>: Abandoned - feature not implemented<br>
<em>Original purpose</em>: Test that multiple users can play piano together in real-time</p>
<p><strong>TC2.5 - Session management</strong></p>
<p><em>Status</em>: Abandoned - feature now listed as non-functional<br>
<em>Original purpose</em>: Test that user remains logged in</p>
<p><strong>TC7.4 - Session management between sessions</strong></p>
<p><em>Status</em>: Abandoned - feature no longer relevant in production<br>
<em>Original purpose</em>: Test that the user's username and UID are displayed in the console</p>
<hr>
</body></html><!--EndFragment-->
</body>
</html>