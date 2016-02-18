
Here is the Gallery Attributes Filter Code ::

`		/**
		 * Filter the list of attachment image attributes.
		 *
		 * @since 2.8.0
		 *
		 * @param array        $attr       Attributes for the image markup.
		 * @param WP_Post      $attachment Image attachment post.
		 * @param string|array $size       Requested size.
		 */
		$attr = apply_filters( 'wp_get_attachment_image_attributes', $attr, $attachment, $size );
		$attr = array_map( 'esc_attr', $attr );
		//$html = rtrim("<img $hwstring");
		$html = rtrim("<p>".substr($attachment->post_title,0,36)."</p><img $hwstring");
		foreach ( $attr as $name => $value ) {
			$html .= " $name=" . '"' . $value . '"';
		}
		$html .= ' />';
	}

	return $html;
}

I used This Code Here : - [LovelyHDWallpaper.com](http://lovelyhdwallpaper.com/)