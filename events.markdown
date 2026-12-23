---
layout: default
title: Events
name: Events
permalink: /events/
---

<div class="table-responsive">
	<table class="table table-bordered table-hover table-stack"> 
		<thead class="thead-light">
			<tr>
				<th> Name </th>
				<th> Type </th>
				<th> Date </th>
				<th> Status </th>
			</tr>
		</thead>
		<tbody>
			{% for event in site.events reversed%}
			<tr> 
				<td scope="row" >
					<a href="{{ event.url | relative_url }}">
						{{ event.title }}
					</a>
				</td>
				<td data-label="Type"> 
					{{ event.type }}
				</td>
				<td data-label="Date">
					{{ event.date_shown }}
				</td>
				<td data-label="Status">
					{{ event.status }}
				</td>
			</tr>
			{% endfor %}
		</tbody>
	</table>
</div>