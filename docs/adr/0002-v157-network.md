# Target the v157 Soulseek network only

We build against the v157 (Qt) network protocol rather than the legacy v156 one. v157 is the currently maintained network with the most active users, and committing to one message set keeps the protocol implementation single-purpose. Supporting v156 as well would roughly double the protocol surface for a small user-count gain.
