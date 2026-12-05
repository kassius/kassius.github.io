<div id="github-activity">Loading recent GitHub activity...</div>

<script>
  async function loadGitHubActivity() {
    const username = "YOUR_USERNAME";
    const container = document.getElementById("github-activity");
    try {
      const res = await fetch(`https://github.com{username}/events/public?per_page=5`);
      const events = await res.json();
      
      const list = events.map(event => {
        const repo = `<a href="https://github.com{event.repo.name}" target="_blank">${event.repo.name}</a>`;
        const date = new Date(event.created_at).toLocaleDateString();
        
        if (event.type === "PushEvent") {
          const count = event.payload.commits?.length || 1;
          return `<li>Pushed ${count} commit(s) to ${repo} <small>(${date})</small></li>`;
        }
        if (event.type === "CreateEvent") {
          return `<li>Created ${event.payload.ref_type} in ${repo} <small>(${date})</small></li>`;
        }
        if (event.type === "PullRequestEvent") {
          return `<li>${event.payload.action} a pull request in ${repo} <small>(${date})</small></li>`;
        }
        if (event.type === "IssuesEvent") {
          return `<li>${event.payload.action} an issue in ${repo} <small>(${date})</small></li>`;
        }
        return `<li>${event.type.replace("Event", "")} on ${repo} <small>(${date})</small></li>`;
      }).join("");

      container.innerHTML = `<ul>${list}</ul>`;
    } catch (err) {
      container.innerHTML = "Could not load GitHub activity.";
    }
  }
  loadGitHubActivity();
</script>
